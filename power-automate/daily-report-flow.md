# Power Automate – RAMP Daily Attendance Report
Trigger: Recurrence, daily 18:00 IST.
Steps: Get items from RAMPAttendance where Date = today → count Present/Absent/Leave → compose HTML summary table → Send email to Director/team recipient.
Flow ID (live): 8d19f56c-1051-45a5-adc6-2310e11b8603. Manually tested successfully.
Note: change the placeholder recipient to the real Director/team email before production use.
