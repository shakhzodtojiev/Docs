# Server Status Report
**Date**: 2026-01-27
**Server**: EC2 (Frankfurt) - 35.159.5.95

## 1. Health Summary
*   **Overall Status**: ✅ **HEALTHY**
*   **Disk**: ✅ **Safe** (83% used, 1.4GB Free) - *Fixed by recent cleanup*
*   **Memory**: ✅ **Stable** (55% Free/Available)
*   **Load**: ✅ **Idle** (0.00)

## 2. Resource Usage Data

### Disk Storage
| Filesystem | Size | Used | Free | Usage % | status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/dev/root` | 7.6G | 6.3G | **1.4G** | 83% | OK |

*Note: We successfully cleared ~1.3GB of old Docker cache.*

### Memory (RAM)
| Type | Total | Used | Free/Avail |
| :--- | :--- | :--- | :--- |
| **Physical** | 914 MB | 414 MB | 302 MB |
| **Swap** | 2.0 GB | 160 MB | 1.8 GB |

### CPU Load
*   **1 min**: 0.00
*   **5 min**: 0.03
*   **15 min**: 0.03
*(The server is currently doing almost no work)*

## 3. Active Containers (Docker)

| Container | Image | Status | Memory Usage |
| :--- | :--- | :--- | :--- |
| `app-web-1` | yangizamon_web | **UP** | 140 MB |
| `app-db-1` | postgres:17 | **UP** | 25 MB |
| `app-nginx-1` | nginx:1.25 | **UP** | 5 MB |
| `app-backup-1` | backup | **UP** | < 1 MB |

## 4. Recommendations
1.  **Disk**: Monitor space. We set up a monthly auto-cleanup script, so it should stay safe.
2.  **Database**: Regularly use `./sync_db.sh` to backup data to your local machine.
