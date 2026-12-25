# Dataverse Alternative Schema
Table cr_rampmember: cr_name, cr_memberid, cr_team.
Table cr_rampattendance: cr_member (lookup), cr_date, cr_status (choice Present/Absent/Leave), cr_checkin, cr_remarks.
Swap the SharePoint data source for these tables; Power Fx Patch/Filter formulas are unchanged apart from source name.
