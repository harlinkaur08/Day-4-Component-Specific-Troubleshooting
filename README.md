# Day 4 – Component-Specific Troubleshooting

## Objective
To diagnose RAM, storage, and display adapter issues using Windows diagnostic tools and prepare a hardware troubleshooting service ticket.

## Client Details
- **Client:** Rangoli Textiles
- **Location:** Surat
- **Terminal:** RT-PC-04
- **Test System:** Dell G15 5511

## Tasks Completed

### Task 1: RAM Diagnostic
Ran Windows Memory Diagnostic in Standard mode and collected the result using PowerShell.

**Result:** No memory errors detected.

**File:** `ram_test_result.txt`

### Task 2: Storage Diagnostic
Performed storage checks using CHKDSK and PowerShell Storage Reliability Counters.

Recorded:
- Temperature: 48°C
- Wear: 0
- Read errors: Not exposed
- Write errors: Not exposed
- Power-on hours: Not exposed

**Note:** CHKDSK returned Access is denied, so the read-only disk check could not be completed.

**File:** `disk_check.txt`

### Task 3: GPU / Display Diagnostic
Generated a DirectX Diagnostic report and checked Windows Display events.

Detected display adapters:
- Intel UHD Graphics
- NVIDIA GeForce RTX 3050 Laptop GPU

**Result:** Zero Display events found in the last 30 days.

**Files:**
- `gpu_report.txt`
- `gpu_health.txt`

### Task 4: Hardware Service Ticket
Created a service ticket for the fictional billing terminal RT-PC-04 using the collected diagnostic evidence.

**Ticket ID:** RT-2026-014

**Final Action:** Monitor

**File:** `RT-2026-014.txt`

## Final Submission
All four required assignment files were collected into a ZIP archive.

**ZIP File:** `rangoli_s4.zip`

## Conclusion
This practical helped me understand how to check RAM, storage, and GPU health using Windows tools, record diagnostic evidence, and prepare a hardware troubleshooting service ticket.
