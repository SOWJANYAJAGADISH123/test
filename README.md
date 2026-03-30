# Module Specification: PXE Boot Reboot API

## Document Metadata

| Field            | Value                        |
|------------------|------------------------------|
| **Document ID**  | MS-001                       |
| **Module Name**  | PXE Boot Reboot API          |
| **Status**       | Draft                        |
| **Version**      | 1.2                          |
| **Date Created** | 2026-03-29                   |
| **Date Updated** | 2026-03-30                   |
| **Author**       | Sowjanya Jagadish            |

---

## 1. Module Overview

### 1.1 Purpose
Create a RESTful API endpoint named `/reboot` that triggers PXE boot configuration and server reboot operations for Dell iDRAC-managed servers. The API will intelligently enable PXE boot based on MAC address lookup from the PXE mapping file and execute the existing Ansible playbook.

### 1.2 Scope
- REST API endpoint for PXE boot reboot operations
- MAC address-based server identification
- Automatic PXE boot enablement if not already enabled
- Integration with existing `set_pxe_boot.yml` Ansible playbook
- CSV-based configuration lookup from `pxe_mapping_file.csv`

### 1.3 Dependencies
- Existing Ansible playbook: `utils/set_pxe_boot.yml`
- Existing Ansible role: `utils/roles/idrac_pxe_boot`
- PXE mapping file: `input/pxe_mapping_file.csv`
- Dell OpenManage Ansible collection: `dellemc.openmanage`
- Python 3.8+
- Flask/FastAPI web framework
- Ansible Python API
- Omnia Build Stream: Playbook Queue and Watcher Service (OIM Core)

---

## 2. Functional Requirements

### 2.1 API Endpoint Specification

#### Endpoint: POST /api/v1/reboot

**Request Format:**
```json
{
  "mac_address": "aa:bb:cc:dd:ee:ff",
  "force_restart": false,
  "enable_pxe": true
}
```

**Request Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `mac_address` | string | Yes | - | MAC address of the target server (ADMIN_MAC or BMC_MAC) |
| `force_restart` | boolean | No | false | If true, performs ForceRestart; if false, performs GracefulRestart |
| `enable_pxe` | boolean | No | true | If true, enables PXE boot before reboot; if false, only reboots |

**Response Format (Success):**
```json
{
  "status": "success",
  "message": "PXE boot reboot initiated successfully",
  "data": {
    "hostname": "slurm-node1",
    "bmc_ip": "172.17.107.43",
    "admin_mac": "aa:bb:cc:dd:ee:ff",
    "bmc_mac": "aa:bb:cc:dd:ee:gg",
    "service_tag": "ABCD34",
    "pxe_enabled": true,
    "restart_initiated": true,
    "restart_type": "GracefulRestart"
  },
  "timestamp": "2026-03-29T20:34:00Z"
}
```

**Response Format (Error):**
```json
{
  "status": "error",
  "message": "MAC address not found in PXE mapping file",
  "error_code": "MAC_NOT_FOUND",
  "timestamp": "2026-03-29T20:34:00Z"
}
```

**HTTP Status Codes:**
- `200 OK`: Reboot operation initiated successfully
- `400 Bad Request`: Invalid request parameters
- `404 Not Found`: MAC address not found in mapping file
- `500 Internal Server Error`: Server error during operation
- `503 Service Unavailable`: iDRAC unreachable or Ansible execution failed

### 2.2 MAC Address Lookup Logic

**Input:** MAC address (format: `xx:xx:xx:xx:xx:xx` or `xx-xx-xx-xx-xx-xx`)

**Process:**
1. Normalize MAC address format (convert to lowercase, standardize separator)
2. Read `input/pxe_mapping_file.csv`
3. Search for MAC address in both `ADMIN_MAC` and `BMC_MAC` columns
4. Extract corresponding row data:
   - `HOSTNAME`
   - `BMC_IP`
   - `ADMIN_MAC`
   - `BMC_MAC`
   - `SERVICE_TAG`
   - `FUNCTIONAL_GROUP_NAME`
   - `GROUP_NAME`

**Output:** Server configuration dictionary or error if not found

### 2.3 PXE Boot Enablement Logic

**Condition Check:**
- If `enable_pxe` parameter is `true` (default)
- The API will pass the normalized target `mac_address` to the Ansible Playbook as an `extra_var`.
- The Ansible Playbook will handle checking the boot status and applying the specific NIC configuration.

**Ansible-side Actions (via existing dellemc.openmanage modules):**
1. **Query NIC Inventory:** Retrieve server NIC inventory using `dellemc.openmanage.idrac_system_info`.
2. **Match MAC to NIC FQDD:** Filter the returned NIC list to find the NIC identifier (FQDD) whose `MACAddress` matches the target `mac_address` (e.g., `NIC.Integrated.1-1-1`).
3. **Set Specific Boot Target:** If the boot configuration does not already point to this NIC:
   - Set `boot_source_override_target` to `uefi_target`
   - Set `uefi_target_boot_source_override` to the discovered NIC FQDD
   - Set `boot_source_override_enabled` to `Once` (or `Continuous`)
   - Set `boot_source_override_mode` to `uefi`

### 2.4 Playbook Execution via Build Stream Watcher

**Execution Method (authoritative):**
- The Reboot API submits a Playbook Request to the Build Stream Playbook Queue using the existing Playbook Queue service.
- The Playbook Watcher Service (running in the OIM Core container) picks up the request and executes `utils/set_pxe_boot.yml` inside `omnia_core`.
- No direct Ansible execution from the API process; the watcher is the single executor.

**Request Fields (submitted to queue):**
- `job_id`: Correlation/job identifier (UUID or alphanumeric)
- `stage_name`: Logical stage name, e.g., `pxe-boot-reboot`
- `playbook_path`: Playbook name `set_pxe_boot.yml` (allowlisted by the watcher in the current deployment)
- `extra_vars`:
  - `target_mac`: Normalized MAC used for NIC selection
  - `force_restart`: Boolean from request
  - `api_mode`: true (to enable API mode logic in playbook if applicable)
  - Optional: dynamic inventory variables if used
- `inventory_file_path` (optional): When a generated inventory file is required
- `correlation_id`, `timeout_minutes`, `submitted_at`, `request_id`: Managed by the queue client

**Dynamic Inventory Generation (Mirroring discovery_validations):**
To align with the existing `discovery_validations` mechanism and `idrac_pxe_boot/tasks/pre_checks.yml` logic, the API will generate a plain text INI-format inventory file (similar to the `bmc_inventory.j2` template output) containing the single target BMC IP.

**Format:**
```ini
[bmc]
<BMC_IP>
```

This file path is passed as `inventory_file_path` to the Build Stream Queue. Because the file defines the `bmc` group, the playbook's `pre_checks.yml` will set `custom_inventory_provided: true` (since `groups['bmc'] is defined`) and skip the default bulk CSV-based auto-generation block, safely targeting just the requested node. The credentials and restart flags are passed via `extra_vars` or standard credential utilities.

**Playbook Modifications Required:**
- Accept dynamic inventory from API
- Support single-host execution
- Return structured status for API response

Note: PXE flow and role logic remain unchanged; only the execution path is via the Build Stream Playbook Watcher instead of direct Ansible invocation from the API.

---

## 3. Technical Architecture

### 3.1 Component Diagram

```mermaid
sequenceDiagram
    participant GitLab CI/CD
    participant Reboot API
    participant MAC Lookup
    participant Playbook Queue (NFS)
    participant Playbook Watcher
    participant Ansible Core
    participant Dell iDRAC BMC

    GitLab CI/CD->>Reboot API: POST /api/v1/reboot (mac_address)
    activate Reboot API
    
    Reboot API->>MAC Lookup: search(mac_address)
    MAC Lookup-->>Reboot API: Server Info (BMC_IP, hostname, target_mac)
    
    Reboot API->>Playbook Queue (NFS): Submit PlaybookRequest(set_pxe_boot.yml, extra_vars)
    Playbook Queue (NFS)-->>Reboot API: Request queued (job_id)
    
    Reboot API-->>GitLab CI/CD: 200 OK (Synchronous Ack)
    deactivate Reboot API
    
    loop Polling
        Playbook Watcher->>Playbook Queue (NFS): Poll for new requests
    end
    
    Playbook Queue (NFS)-->>Playbook Watcher: PlaybookRequest
    activate Playbook Watcher
    
    Playbook Watcher->>Ansible Core: Execute set_pxe_boot.yml
    activate Ansible Core
    
    Ansible Core->>Dell iDRAC BMC: Query NIC Inventory (idrac_system_info)
    Dell iDRAC BMC-->>Ansible Core: NIC list (MACs & FQDDs)
    
    Ansible Core->>Ansible Core: Map target_mac to NIC FQDD
    
    Ansible Core->>Dell iDRAC BMC: Set UEFI Boot Override (idrac_boot)
    Dell iDRAC BMC-->>Ansible Core: Success
    
    Ansible Core->>Dell iDRAC BMC: Restart Server (redfish_powerstate)
    Dell iDRAC BMC-->>Ansible Core: Success
    
    Ansible Core-->>Playbook Watcher: Playbook Complete
    deactivate Ansible Core
    
    Playbook Watcher->>Playbook Queue (NFS): Write Execution Results
    deactivate Playbook Watcher
```

### 3.2 Data Flow

```
1. GitLab Pipeline sends POST request to BSM_API_URL/api/v1/reboot (using BSM_API auth variables)
   ↓
2. API validates request parameters
   ↓
3. MAC Lookup Module searches pxe_mapping_file.csv
   ↓
4. If found: Extract BMC_IP, hostname, service_tag, and original target_mac
   If not found: Return 404 error
   ↓
5. API builds a Playbook Request with playbook `set_pxe_boot.yml`, `extra_vars` (target_mac, force_restart), and optional inventory
   ↓
6. API submits the request to the Build Stream Playbook Queue (NFS requests/)
   ↓
7. Playbook Watcher picks the request and executes ansible-playbook inside `omnia_core`
   ↓
8. Playbook runs `idrac_pxe_boot` role to configure PXE and reboot
   ↓
9. Watcher writes execution results/log path to NFS results/
   ↓
10. API returns an immediate acknowledgement (synchronous) including correlation/job_id; detailed logs are available via watcher outputs
```

---

## 4. Code Structure

### 4.1 Directory Structure

```
omnia-build_stream/
├── api/
│   ├── __init__.py
│   ├── app.py                          # Main Flask/FastAPI application
│   ├── routes/
│   │   ├── __init__.py
│   │   └── reboot.py                   # Reboot endpoint handler
│   ├── services/
│   │   ├── __init__.py
│   │   ├── mac_lookup_service.py       # MAC address lookup logic
│   │   ├── pxe_boot_service.py         # PXE boot configuration logic
│   │   └── build_stream_queue_client.py# Submits Playbook Requests to watcher
│   ├── models/
│   │   ├── __init__.py
│   │   ├── request_models.py           # Pydantic/Marshmallow request models
│   │   └── response_models.py          # Response models
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── validators.py               # Input validation utilities
│   │   ├── mac_utils.py                # MAC address normalization
│   │   └── csv_parser.py               # CSV file parsing utilities
│   └── config.py                       # API configuration
├── utils/
│   ├── set_pxe_boot.yml                # Modified Ansible playbook
│   └── roles/
│       └── idrac_pxe_boot/             # Existing role (no changes)
└── input/
    └── pxe_mapping_file.csv            # PXE mapping configuration
```

### 4.2 Module Specifications

#### 4.2.1 API Application (api/app.py)

**Purpose:** Initialize Flask/FastAPI application and register routes

**Functions:**
```python
def create_app() -> Flask/FastAPI:
    """
    Create and configure the Flask/FastAPI application.
    
    Returns:
        Configured application instance
    """
    
def setup_logging() -> None:
    """Configure application logging"""
    
def register_routes(app: Flask/FastAPI) -> None:
    """Register API routes"""
    
def setup_error_handlers(app: Flask/FastAPI) -> None:
    """Configure error handlers"""
```

**Configuration:**
- API host and port
- Logging level
- CORS settings
- Authentication (optional)

#### 4.2.2 Reboot Endpoint Handler (api/routes/reboot.py)

**Purpose:** Handle HTTP requests for reboot endpoint

**Functions:**
```python
@app.route('/api/v1/reboot', methods=['POST'])
def reboot_server() -> Response:
    """
    Handle PXE boot reboot request.
    
    Request Body:
        {
            "mac_address": str,
            "force_restart": bool (optional),
            "enable_pxe": bool (optional)
        }
    
    Returns:
        JSON response with operation status
        
    Raises:
        400: Invalid request parameters
        404: MAC address not found
        500: Internal server error
        503: Service unavailable
    """
```

**Implementation Steps:**
1. Validate request JSON schema
2. Extract and normalize MAC address
3. Call MAC lookup service
4. Call PXE boot service
5. Call Build Stream queue client
6. Format and return response

#### 4.2.3 MAC Lookup Service (api/services/mac_lookup_service.py)

**Purpose:** Search for server information by MAC address

**Class Definition:**
```python
class MACLookupService:
    """Service for MAC address lookup in PXE mapping file"""
    
    def __init__(self, csv_file_path: str):
        """
        Initialize MAC lookup service.
        
        Args:
            csv_file_path: Path to pxe_mapping_file.csv
        """
        self.csv_file_path = csv_file_path
        self.mapping_data = None
        
    def load_mapping_file(self) -> None:
        """Load and parse CSV mapping file"""
        
    def normalize_mac(self, mac_address: str) -> str:
        """
        Normalize MAC address format.
        
        Args:
            mac_address: MAC address in any format
            
        Returns:
            Normalized MAC address (lowercase, colon-separated)
            
        Example:
            "AA:BB:CC:DD:EE:FF" -> "aa:bb:cc:dd:ee:ff"
            "AA-BB-CC-DD-EE-FF" -> "aa:bb:cc:dd:ee:ff"
        """
        
    def find_server_by_mac(self, mac_address: str) -> dict:
        """
        Find server information by MAC address.
        
        Args:
            mac_address: MAC address to search for
            
        Returns:
            Dictionary containing server information:
            {
                "hostname": str,
                "bmc_ip": str,
                "admin_mac": str,
                "bmc_mac": str,
                "service_tag": str,
                "functional_group": str,
                "group_name": str,
                "admin_ip": str
            }
            
        Raises:
            ValueError: If MAC address not found
        """
```

**Algorithm:**
```python
def find_server_by_mac(self, mac_address: str) -> dict:
    # 1. Normalize input MAC address
    normalized_mac = self.normalize_mac(mac_address)
    
    # 2. Load CSV if not already loaded
    if not self.mapping_data:
        self.load_mapping_file()
    
    # 3. Search in ADMIN_MAC column
    for row in self.mapping_data:
        if self.normalize_mac(row['ADMIN_MAC']) == normalized_mac:
            return self._extract_server_info(row)
    
    # 4. Search in BMC_MAC column
    for row in self.mapping_data:
        if self.normalize_mac(row['BMC_MAC']) == normalized_mac:
            return self._extract_server_info(row)
    
    # 5. If not found, raise error
    raise ValueError(f"MAC address {mac_address} not found in mapping file")
```

#### 4.2.4 Build Stream Queue Client (api/services/build_stream_queue_client.py)

**Purpose:** Submit Playbook Requests to the Build Stream Playbook Queue for watcher execution.

**Class Definition:**
```python
class BuildStreamQueueClient:
    """Thin wrapper around Build Stream PlaybookQueueRequestService"""
    
    def __init__(self, queue_service):
        """
        Args:
            queue_service: Instance of PlaybookQueueRequestService
        """
        self.queue_service = queue_service

    def submit_set_pxe_boot_request(
        self,
        job_id: str,
        bmc_ip: str,
        target_mac: str,
        force_restart: bool,
        inventory_file_path: str | None,
        correlation_id: str,
    ) -> str:
        """Build and submit the Playbook Request; returns request file path or id"""
        # Implementation uses existing PlaybookRequest entity and repository
```

Integration: The Reboot API composes this client with the existing Build Stream services; no changes to the Playbook Watcher are required.

Note: The PXE playbook and role remain unchanged; only the execution path changes.

---

## 5. Modified Ansible Playbook

### 5.1 Changes to utils/set_pxe_boot.yml

**Modifications Required:**

1. **Support Dynamic Inventory & target_mac Variable:**
```yaml
# Add conditional check for dynamic inventory
- name: Validate BMC group exists in inventory
  hosts: localhost
  connection: local
  gather_facts: false
  tasks:
    - name: Check if bmc group exists in inventory
      ansible.builtin.fail:
        msg: "Failed. 'bmc' group not found in inventory or has no hosts."
      when: 
        - groups['bmc'] is not defined or groups['bmc'] | length | int == 0
        - not (api_mode | default(false))  # Skip check in API mode
```

### 5.2 Changes to utils/roles/idrac_pxe_boot/tasks/main.yml

**Modifications Required:**

1. **Query NIC inventory and map to target_mac:**
```yaml
- name: Get System Inventory (includes NICs)
  when: target_mac is defined
  dellemc.openmanage.idrac_system_info:
    idrac_ip: "{{ inventory_hostname }}"
    idrac_user: "{{ bmc_username }}"
    idrac_password: "{{ bmc_password }}"
    validate_certs: false
  register: sys_info

- name: Find specific NIC FQDD based on MAC
  when: target_mac is defined
  vars:
    mac_norm: "{{ target_mac | lower }}"
  ansible.builtin.set_fact:
    target_nic_fqdd: "{{ (sys_info.system_info.NIC | selectattr('MACAddress', 'equalto', mac_norm) | list | first).FQDD | default(omit) }}"

- name: Fail if MAC not found on server
  when: target_mac is defined and (target_nic_fqdd is not defined or target_nic_fqdd == '')
  ansible.builtin.fail:
    msg: "Target MAC {{ target_mac }} not found on server {{ inventory_hostname }}"
```

2. **Modify Boot Override task to target specific NIC:**
```yaml
- name: Set boot option from PXE (specific NIC via UEFI target)
  dellemc.openmanage.idrac_boot:
    idrac_ip: "{{ inventory_hostname }}"
    idrac_user: "{{ bmc_username }}"
    idrac_password: "{{ bmc_password }}"
    validate_certs: false
    boot_source_override_mode: uefi
    boot_source_override_target: "uefi_target"
    uefi_target_boot_source_override: "{{ target_nic_fqdd }}"
    boot_source_override_enabled: "once"
    reset_type: "none" # Don't restart here; power action happens later
  register: pxe_provisioning
  ignore_errors: true
  ignore_unreachable: true
```

---

## 6. Data Models

### 6.1 Request Models (api/models/request_models.py)

```python
from pydantic import BaseModel, Field, validator
import re

class RebootRequest(BaseModel):
    """Request model for reboot endpoint"""
    
    mac_address: str = Field(
        ...,
        description="MAC address of target server (ADMIN_MAC or BMC_MAC)",
        example="aa:bb:cc:dd:ee:ff"
    )
    force_restart: bool = Field(
        default=False,
        description="If true, performs ForceRestart; if false, performs GracefulRestart"
    )
    enable_pxe: bool = Field(
        default=True,
        description="If true, enables PXE boot before reboot"
    )
    
    @validator('mac_address')
    def validate_mac_address(cls, v):
        """Validate MAC address format"""
        # Remove common separators
        mac_clean = v.replace(':', '').replace('-', '').replace('.', '')
        
        # Check if valid hex and correct length
        if not re.match(r'^[0-9A-Fa-f]{12}$', mac_clean):
            raise ValueError('Invalid MAC address format')
        
        return v.lower()
```

### 6.2 Response Models (api/models/response_models.py)

```python
from pydantic import BaseModel
from typing import Optional
from datetime import datetime

class ServerInfo(BaseModel):
    """Server information model"""
    hostname: str
    bmc_ip: str
    admin_mac: str
    bmc_mac: str
    service_tag: str
    pxe_enabled: bool
    restart_initiated: bool
    restart_type: str

class RebootResponse(BaseModel):
    """Response model for reboot endpoint"""
    status: str  # "success" or "error"
    message: str
    data: Optional[ServerInfo] = None
    error_code: Optional[str] = None
    timestamp: datetime = Field(default_factory=datetime.utcnow)

class ErrorResponse(BaseModel):
    """Error response model"""
    status: str = "error"
    message: str
    error_code: str
    timestamp: datetime = Field(default_factory=datetime.utcnow)
```

---

## 7. Error Handling

### 7.1 Error Codes

| Error Code | HTTP Status | Description | Resolution |
|------------|-------------|-------------|------------|
| `INVALID_MAC_FORMAT` | 400 | MAC address format is invalid | Provide valid MAC address format |
| `MAC_NOT_FOUND` | 404 | MAC address not found in mapping file | Verify MAC address exists in CSV |
| `CSV_READ_ERROR` | 500 | Failed to read PXE mapping file | Check file permissions and format |
| `IDRAC_UNREACHABLE` | 503 | iDRAC BMC is unreachable | Verify network connectivity |
| `IDRAC_AUTH_FAILED` | 401 | iDRAC authentication failed | Verify BMC credentials |
| `PXE_ENABLE_FAILED` | 500 | Failed to enable PXE boot | Check iDRAC firmware and settings |
| `QUEUE_SUBMIT_FAILED` | 500 | Playbook queue submission failed | Check Build Stream services |
| `LC_NOT_READY` | 503 | Lifecycle Controller not ready | Wait and retry |
| `RESTART_FAILED` | 500 | Server restart operation failed | Check server power state |

### 7.2 Error Handling Flow

```python
def reboot_server():
    try:
        # 1. Validate request
        request_data = RebootRequest(**request.json)
        
    except ValidationError as e:
        return ErrorResponse(
            message="Invalid request parameters",
            error_code="INVALID_REQUEST"
        ), 400
    
    try:
        # 2. MAC lookup
        server_info = mac_lookup_service.find_server_by_mac(
            request_data.mac_address
        )
        
    except ValueError as e:
        return ErrorResponse(
            message=str(e),
            error_code="MAC_NOT_FOUND"
        ), 404
    
    try:
        # 3. Enable PXE boot
        if request_data.enable_pxe:
            pxe_result = pxe_boot_service.enable_pxe_boot(
                server_info['bmc_ip']
            )
            
    except ConnectionError as e:
        return ErrorResponse(
            message="iDRAC unreachable",
            error_code="IDRAC_UNREACHABLE"
        ), 503
    
    try:
        # 4. Submit to Build Stream Queue
        queue_result = queue_client.submit_set_pxe_boot_request(
            job_id=job_id,
            bmc_ip=server_info['bmc_ip'],
            target_mac=request_data.mac_address,
            force_restart=request_data.force_restart,
            inventory_file_path=inventory_path,
            correlation_id=correlation_id
        )
        
    except Exception as e:
        return ErrorResponse(
            message="Queue submission failed",
            error_code="QUEUE_SUBMIT_FAILED"
        ), 500
    
    # 5. Return success response
    return RebootResponse(
        status="success",
        message="PXE boot reboot initiated successfully",
        data=ServerInfo(**server_info)
    ), 200
```

---

## 8. Configuration

### 8.1 API Configuration (api/config.py)

```python
import os
from pathlib import Path

class Config:
    """API configuration"""
    
    # API Settings
    API_HOST = os.getenv('API_HOST', '0.0.0.0')
    API_PORT = int(os.getenv('API_PORT', 5000))
    API_DEBUG = os.getenv('API_DEBUG', 'False').lower() == 'true'
    
    # File Paths
    BASE_DIR = Path(__file__).parent.parent
    PXE_MAPPING_FILE = BASE_DIR / 'input' / 'pxe_mapping_file.csv'
    ANSIBLE_PLAYBOOK = BASE_DIR / 'utils' / 'set_pxe_boot.yml'
    
    # iDRAC Credentials (from environment or credential utility)
    IDRAC_USERNAME = os.getenv('IDRAC_USERNAME', '')
    IDRAC_PASSWORD = os.getenv('IDRAC_PASSWORD', '')
    
    # Build Stream Queue Settings
    PLAYBOOK_QUEUE_BASE = os.getenv('PLAYBOOK_QUEUE_BASE', '/opt/omnia/build_stream/playbook_queue')
    NFS_SHARE_PATH = os.getenv('NFS_SHARE_PATH', '/opt/omnia')
    
    # Logging
    LOG_LEVEL = os.getenv('LOG_LEVEL', 'INFO')
    LOG_FILE = '/var/log/omnia/pxe_boot_api.log'
    
    # Security
    API_KEY_REQUIRED = os.getenv('API_KEY_REQUIRED', 'False').lower() == 'true'
    API_KEY = os.getenv('API_KEY', '')
    
    # Timeouts
    IDRAC_TIMEOUT = int(os.getenv('IDRAC_TIMEOUT', 30))
    QUEUE_TIMEOUT = int(os.getenv('QUEUE_TIMEOUT', 30))
```

---

## 9. Testing Specifications

### 9.1 Unit Tests

**Test File:** `tests/unit/test_mac_lookup_service.py`

```python
import pytest
from api.services.mac_lookup_service import MACLookupService

class TestMACLookupService:
    
    def test_normalize_mac_colon_format(self):
        """Test MAC normalization with colon format"""
        service = MACLookupService('test.csv')
        result = service.normalize_mac('AA:BB:CC:DD:EE:FF')
        assert result == 'aa:bb:cc:dd:ee:ff'
    
    def test_normalize_mac_dash_format(self):
        """Test MAC normalization with dash format"""
        service = MACLookupService('test.csv')
        result = service.normalize_mac('AA-BB-CC-DD-EE-FF')
        assert result == 'aa:bb:cc:dd:ee:ff'
    
    def test_find_server_by_admin_mac(self):
        """Test finding server by ADMIN_MAC"""
        service = MACLookupService('test_data/pxe_mapping.csv')
        result = service.find_server_by_mac('aa:bb:cc:dd:ee:ff')
        assert result['hostname'] == 'slurm-node1'
        assert result['bmc_ip'] == '172.17.107.43'
    
    def test_find_server_by_bmc_mac(self):
        """Test finding server by BMC_MAC"""
        service = MACLookupService('test_data/pxe_mapping.csv')
        result = service.find_server_by_mac('aa:bb:cc:dd:ee:gg')
        assert result['hostname'] == 'slurm-node1'
    
    def test_mac_not_found_raises_error(self):
        """Test that ValueError is raised for non-existent MAC"""
        service = MACLookupService('test_data/pxe_mapping.csv')
        with pytest.raises(ValueError, match="MAC address .* not found"):
            service.find_server_by_mac('ff:ff:ff:ff:ff:ff')
```

### 9.2 Integration Tests

**Test File:** `tests/integration/test_reboot_endpoint.py`

```python
import pytest
from api.app import create_app

@pytest.fixture
def client():
    app = create_app()
    app.config['TESTING'] = True
    with app.test_client() as client:
        yield client

class TestRebootEndpoint:
    
    def test_reboot_success(self, client):
        """Test successful reboot request"""
        response = client.post('/api/v1/reboot', json={
            'mac_address': 'aa:bb:cc:dd:ee:ff',
            'force_restart': False,
            'enable_pxe': True
        })
        assert response.status_code == 200
        data = response.get_json()
        assert data['status'] == 'success'
        assert 'data' in data
    
    def test_reboot_invalid_mac_format(self, client):
        """Test reboot with invalid MAC format"""
        response = client.post('/api/v1/reboot', json={
            'mac_address': 'invalid-mac'
        })
        assert response.status_code == 400
        data = response.get_json()
        assert data['error_code'] == 'INVALID_MAC_FORMAT'
    
    def test_reboot_mac_not_found(self, client):
        """Test reboot with non-existent MAC"""
        response = client.post('/api/v1/reboot', json={
            'mac_address': 'ff:ff:ff:ff:ff:ff'
        })
        assert response.status_code == 404
        data = response.get_json()
        assert data['error_code'] == 'MAC_NOT_FOUND'
```

### 9.3 End-to-End Tests

**Test Scenario:** Complete reboot flow with mock iDRAC

```python
def test_complete_reboot_flow():
    """Test complete reboot flow from API to queue submission"""
    # 1. Mock iDRAC responses
    # 2. Send API request
    # 3. Verify MAC lookup
    # 4. Verify queue submission
    # 5. Verify response format
```

---

## 10. Deployment Specifications

### 10.1 Installation Steps

```bash
# 1. Install Python dependencies
pip install -r requirements.txt

# 2. Install Ansible collections
ansible-galaxy collection install dellemc.openmanage

# 3. Set up environment variables
export API_HOST=0.0.0.0
export API_PORT=5000
export IDRAC_USERNAME=<username>
export IDRAC_PASSWORD=<password>
export PLAYBOOK_QUEUE_BASE=/opt/omnia/build_stream/playbook_queue
export NFS_SHARE_PATH=/opt/omnia

# 4. Create log directories
mkdir -p /var/log/omnia
mkdir -p /tmp/ansible_inventory

# 5. Set permissions
chmod 755 /var/log/omnia
chmod 755 /tmp/ansible_inventory

# 6. Start API server (already running in current environment; no changes required)
# python api/app.py
```

### 10.2 Requirements File (requirements.txt)

```
flask==2.3.0
flask-cors==4.0.0
pydantic==2.0.0
ansible==8.0.0
ansible-runner==2.3.0
requests==2.31.0
pyyaml==6.0
python-dotenv==1.0.0
```

### 10.3 Systemd Service (optional)

```ini
[Unit]
Description=Omnia PXE Boot Reboot API
After=network.target

[Service]
Type=simple
User=omnia
WorkingDirectory=/opt/omnia
Environment="PATH=/opt/omnia/venv/bin"
ExecStart=/opt/omnia/venv/bin/python api/app.py
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

---

## 11. API Usage Examples

### 11.1 cURL Examples

**Basic Reboot Request:**
```bash
curl -X POST http://localhost:5000/api/v1/reboot \
  -H "Content-Type: application/json" \
  -d '{
    "mac_address": "aa:bb:cc:dd:ee:ff"
  }'
```

**Force Restart:**
```bash
curl -X POST http://localhost:5000/api/v1/reboot \
  -H "Content-Type: application/json" \
  -d '{
    "mac_address": "aa:bb:cc:dd:ee:ff",
    "force_restart": true
  }'
```

**Reboot Without PXE Enable:**
```bash
curl -X POST http://localhost:5000/api/v1/reboot \
  -H "Content-Type: application/json" \
  -d '{
    "mac_address": "aa:bb:cc:dd:ee:ff",
    "enable_pxe": false
  }'
```

### 11.2 Python Client Example

```python
import requests

def reboot_server(mac_address, force_restart=False):
    """Reboot server via API"""
    url = "http://localhost:5000/api/v1/reboot"
    payload = {
        "mac_address": mac_address,
        "force_restart": force_restart,
        "enable_pxe": True
    }
    
    response = requests.post(url, json=payload)
    
    if response.status_code == 200:
        print(f"Success: {response.json()['message']}")
        return response.json()['data']
    else:
        print(f"Error: {response.json()['message']}")
        return None

# Usage
server_info = reboot_server("aa:bb:cc:dd:ee:ff")
```

### 11.3 GitLab Pipeline CI/CD Example

The API is natively designed to be triggered from the Omnia GitLab CI/CD pipeline using the Build Stream API configuration variables (`BSM_API_URL`, `BSM_API_USERNAME`, `BSM_API_PASSWORD`, `BSM_API_CERT`).

**GitLab CI Job Definition (`.gitlab-ci.yml`):**
```yaml
trigger_pxe_reboot:
  stage: provision
  image: curlimages/curl:latest
  script:
    - >
      curl --cacert "$BSM_API_CERT" -X POST "$BSM_API_URL/api/v1/reboot"
      -u "$BSM_API_USERNAME:$BSM_API_PASSWORD"
      -H "Content-Type: application/json"
      -d '{
        "mac_address": "'"$TARGET_MAC"'",
        "force_restart": true,
        "enable_pxe": true
      }'
  rules:
    - if: $TARGET_MAC != null
```

---

### 12.1 Authentication
- Implement API key authentication
- Support OAuth2/JWT tokens for enterprise integration
- Store credentials securely (environment variables, vault)

### 12.2 Authorization
- Role-based access control (RBAC)
- Limit reboot operations to authorized users
- Audit logging for all operations

### 12.3 Input Validation
- Strict MAC address format validation
- Parameter sanitization
- Rate limiting to prevent abuse

### 12.4 Network Security
- HTTPS/TLS encryption
- Firewall rules for API access
- VPN or private network deployment

---

## 13. Monitoring and Logging

### 13.1 Logging Requirements

**Log Levels:**
- `DEBUG`: Detailed execution flow
- `INFO`: Normal operations
- `WARNING`: Non-critical issues
- `ERROR`: Operation failures
- `CRITICAL`: System failures

**Log Format:**
```
[2026-03-29 20:34:00] [INFO] [reboot_endpoint] Received reboot request for MAC: aa:bb:cc:dd:ee:ff
[2026-03-29 20:34:01] [INFO] [mac_lookup] Found server: slurm-node1 (BMC: 172.17.107.43)
[2026-03-29 20:34:02] [INFO] [queue_client] Submitted playbook request to queue: pxe-boot-reboot_12345
[2026-03-29 20:34:03] [INFO] [reboot_endpoint] Reboot operation queued for slurm-node1
```

### 13.2 Metrics

**Key Metrics to Track:**
- API request count
- Success/failure rate
- Average response time
- Queue submission time
- iDRAC connectivity status
- Error rate by error code

---

## 14. Future Enhancements

### 14.1 Batch Operations
- Support multiple MAC addresses in single request
- Parallel execution for multiple servers
- Bulk reboot scheduling

### 14.2 Status Monitoring
- GET endpoint to check reboot status
- WebSocket for real-time progress updates
- Server health monitoring

### 14.3 Advanced Features
- Scheduled reboots
- Conditional reboots based on server state
- Integration with monitoring systems
- Notification system (email, Slack, etc.)

---

## 15. Code Generation Guidelines

This module specification is designed to enable direct code generation. Follow these guidelines:

### 15.1 Implementation Order
1. Create directory structure
2. Implement data models (request/response)
3. Implement utility functions (MAC normalization, CSV parsing)
4. Implement service layer (MAC lookup, PXE boot, Build Stream queue client)
5. Implement API endpoint handler
6. Modify Ansible playbook
7. Write unit tests
8. Write integration tests
9. Create deployment scripts

### 15.2 Code Quality Standards
- Follow PEP 8 style guide for Python code
- Use type hints for all functions
- Write docstrings for all classes and functions
- Implement comprehensive error handling
- Add logging at appropriate levels
- Write unit tests with >80% coverage

### 15.3 Documentation Requirements
- API documentation (OpenAPI/Swagger)
- Code comments for complex logic
- README with setup instructions
- Example usage scripts
- Troubleshooting guide

---

## 16. Acceptance Criteria

### 16.1 Functional Acceptance
- ✅ API accepts POST requests with MAC address
- ✅ MAC address lookup works for both ADMIN_MAC and BMC_MAC
- ✅ PXE boot is enabled if not already enabled
- ✅ Playbook request submitted to Build Stream queue
- ✅ Server reboots with correct restart type
- ✅ API returns structured JSON response
- ✅ Error handling works for all error scenarios

### 16.2 Non-Functional Acceptance
- ✅ API response time < 2 seconds (queue submission)
- ✅ Queue submission completes within 30 seconds
- ✅ API handles concurrent requests
- ✅ Logging captures all operations
- ✅ Error messages are clear and actionable
- ✅ Code coverage > 80%

### 16.3 Integration Acceptance
- ✅ Integrates with existing Omnia infrastructure
- ✅ Uses existing Build Stream Playbook Queue services
- ✅ Compatible with current Ansible version
- ✅ Works with Dell iDRAC 9/10
- ✅ Supports existing PXE mapping file format
- ✅ No changes required to Playbook Watcher service

---

## 17. Module Mapping Summary

### 17.1 Required Ansible Modules

| Task | Module | Purpose |
|------|--------|---------|
| NIC Discovery | `dellemc.openmanage.idrac_system_info` | Get NIC inventory with MAC → FQDD mapping |
| Boot Config | `dellemc.openmanage.idrac_boot` | Set UEFI target boot to specific NIC |
| Power Control | `dellemc.openmanage.redfish_powerstate` | Server restart operations |
| LC Status | `dellemc.openmanage.idrac_lifecycle_controller_status_info` | Readiness checks |

### 17.2 Build Stream Integration

| Component | Purpose | Status |
|-----------|---------|--------|
| Playbook Queue Service | Submit playbook requests | ✅ Existing |
| Playbook Watcher Service | Execute playbooks in OIM Core | ✅ Existing |
| NFS Queue Storage | Request/result storage | ✅ Existing |
| `set_pxe_boot.yml` | PXE boot configuration | ✅ Modified for API mode |
| `idrac_pxe_boot` role | NIC discovery and boot configuration | ✅ Enhanced with MAC mapping |

### 17.3 Custom Module Requirements

**No custom Ansible module is required.** All functionality can be achieved using existing modules from the `dellemc.openmanage` collection.

---

## 18. Appendices

### Appendix A: Sample PXE Mapping File

```csv
FUNCTIONAL_GROUP_NAME,GROUP_NAME,SERVICE_TAG,PARENT_SERVICE_TAG,HOSTNAME,ADMIN_MAC,ADMIN_IP,BMC_MAC,BMC_IP
slurm_control_node_x86_64,grp0,ABCD12,,slurm-control-node1,xx:yy:zz:aa:bb:cc,172.16.107.52,xx:yy:zz:aa:bb:dd,172.17.107.52
slurm_node_aarch64,grp1,ABCD34,ABFL82,slurm-node1,aa:bb:cc:dd:ee:ff,172.16.107.43,aa:bb:cc:dd:ee:gg,172.17.107.43
```

### Appendix B: iDRAC API Endpoints

- Boot configuration: `/redfish/v1/Systems/System.Embedded.1/BootOptions`
- Power control: `/redfish/v1/Systems/System.Embedded.1/Actions/ComputerSystem.Reset`
- Lifecycle Controller: `/redfish/v1/Managers/iDRAC.Embedded.1/Attributes`

### Appendix C: Ansible Module References

- `dellemc.openmanage.idrac_system_info`: System inventory including NICs
- `dellemc.openmanage.idrac_boot`: Boot configuration
- `dellemc.openmanage.redfish_powerstate`: Power management
- `dellemc.openmanage.idrac_lifecycle_controller_status_info`: LC status

### Appendix D: Build Stream Integration Details

**Queue File Structure:**
```
/opt/omnia/build_stream/playbook_queue/
├── requests/
│   └── {job_id}_{stage_name}_{timestamp}.json
├── processing/
├── results/
│   └── {job_id}_{stage_name}_{timestamp}.json
└── archive/
    ├── requests/
    └── results/
```

**Request JSON Example:**
```json
{
  "job_id": "pxe-reboot-12345",
  "stage_name": "pxe-boot-reboot",
  "playbook_path": "set_pxe_boot.yml",
  "extra_vars": {
    "target_mac": "aa:bb:cc:dd:ee:ff",
    "force_restart": false,
    "api_mode": true
  },
  "inventory_file_path": "/tmp/ansible_inventory/pxe_reboot_12345.yml",
  "correlation_id": "req-67890",
  "timeout_minutes": 30,
  "submitted_at": "2026-03-29T20:34:00Z",
  "request_id": "req-67890"
}
```

---

**End of Module Specification**
