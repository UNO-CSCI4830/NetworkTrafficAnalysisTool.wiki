# Sprint Progress

---

## Sprint 1

**Sprint end-date:** March 31, 2026

### Goals

- [x] Detect active connections — FR4
- [x] Correlate connections with processes — FR2
- [x] Recognize malware ports — FR1
- [x] Identify benign sockets — FR3
- [x] Initial project setup
- [x] Light testing

### Feature Status

| Feature | Issue | PR | Status |
|---|---|---|---|
| FR1. Malware Port Recognition | #18 | — | Done |
| FR2. Process Correlation | #19 | — | Done |
| FR3. Benign Socket Detection | #20 | — | Done |
| FR4. Active Connections | #22 | — | Done |

### Feature Details

#### FR1. Malware Port Recognition
- [x] Identify known malicious ports
- [x] Flag suspicious activity

#### FR2. Process Correlation
- [x] Map connections to processes
- [x] Display executable info

#### FR3. Benign Socket Detection
- [x] Recognize safe connections
- [x] Reduce false positives

#### FR4. Active Connections
- [x] Display all connections
- [x] Ensure no omissions

---

## Sprint 2

**Sprint end-date:** April 30, 2026

### Goals

- [x] DNS enrichment — FR7
- [x] Data tracking — FR8
- [x] Risk scoring — FR15
- [x] Hashing — FR16
- [x] File outputs — FR17
- [x] Reports — NR8
- [x] Encrypted logs — NR9
- [x] Performance improvements — NR3, NR4

### Feature Status

| Feature | Issue | PR | Status |
|---|---|---|---|
| FR7. DNS Enrichment | #1 | — | Done |
| FR8. Data Tracking | #2 | — | Done |
| FR15. Risk Scoring | #6 | — | Done |
| FR16. SHA-256 Hash | #12 | — | Done |
| FR17. File Output | #13 | — | Done |
| NR8. HTML/Markdown Reports | #14 | — | Done |
| NR9. Encrypted Log Storage | #17 | — | Done |

### Feature Details

#### FR7. DNS Enrichment
- [x] Added DNS lookup for remote IP addresses
- [x] Improved readability of connection information

#### FR8. Per-Process Data Transfer Tracking
- [x] Tracked network activity by process
- [x] Helped users understand which processes were using network resources

#### FR15. Connection Risk Scoring
- [x] Added risk scoring for connections
- [x] Helped identify suspicious network activity

#### FR16. SHA-256 Hash Output
- [x] Generated SHA-256 hashes for process files
- [x] Improved file identification and security analysis

#### FR17. Exact File Output of Processes
- [x] Displayed exact process file paths
- [x] Improved clarity for users reviewing process data

#### NR8. HTML/Markdown Reports
- [x] Generated reports in readable HTML/Markdown format
- [x] Improved report usability

#### NR9. Encrypted Log Storage
- [x] Added encrypted log storage
- [x] Improved security of stored logs

---

## Testing & Bugs

### Unit Testing

- [x] Used PyTest as the testing framework
- [x] Ran individual unit tests
- [x] Ran the full test suite
- [x] Verified all tests passed

### Bug Found

- Missing `netscan_results` folder caused the program to crash when running on a new system.

### Fix / Recommendation

- Recommended that the program automatically create the `netscan_results` directory if it does not already exist.

---

## Notes

- Discord was used for team communication.
- GitHub Issues were used for tracking features and tasks.
- Most major features were completed and closed.
- FR5 was marked as not planned/skipped because the functionality overlapped with existing tracking features.