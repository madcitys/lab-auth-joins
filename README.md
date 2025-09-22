# Reports API

## JOIN Types
- **INNER JOIN**: Only rows with matches in both tables.  
- **LEFT JOIN**: All from left table + matches from right.  
- **RIGHT JOIN**: All from right table + matches from left.  
- **FULL OUTER JOIN**: All rows from both tables.  
- **CROSS JOIN**: Every row combined with every row from the other table.  
- **SELF JOIN**: Table joined with itself.  

## Endpoints
- `GET /api/reports/users-with-roles` → Users and their roles.  
- `GET /api/reports/users-with-profiles` → Users and their profiles.  
- `GET /api/reports/roles-right-join` → Roles and their assigned users.  
- `GET /api/reports/profiles-full-outer` → Users and profiles (even if no match).  
- `GET /api/reports/user-role-combos` → All user/role combinations.  
- `GET /api/reports/referrals` → User referral relationships.  
- `GET /api/reports/latest-login` → Each user’s most recent login.  
