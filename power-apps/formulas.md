# Power Fx Formulas
Mark present:
Patch(RAMPAttendance, Defaults(RAMPAttendance), {Title: ThisItem.Name, MemberID: ThisItem.MemberID, Date: Today(), Status: "Present"})
Today present count:
CountRows(Filter(RAMPAttendance, Date = Today() && Status = "Present"))
Attendance %:
Round(CountRows(Filter(RAMPAttendance, Date = Today() && Status = "Present")) / CountRows(RAMPAttendance) * 100, 1)
