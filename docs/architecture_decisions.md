## Design Decisions

| Design decision        | choice                      |
|------------------------|-----------------------------|
| Allocation approach    | Batch processing            |
| API endpoint           | `POST /slices/batch`        |
| Allocation priority    | 1 is highest                |
| Equal priorities       | FIFO                        |
| Resource dimensions    | Bandwidth + compute         |
| Compute allocation     | Derived from slice type     |
| Insufficient capacity  | Reject request              |
| Resource release       | `DELETE /slices/{slice_id}` |
| Performance simulation | Deterministic               |
| Data storage           | In-memory                   |

These decisions become the initial technical design.