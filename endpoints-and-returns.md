# API Documentation

## Example of a JavaScript Request to the Server

```javascript
async function createUser(name, email, phone, role, username, password) {
    const url = 'https://example.com/create-user/';
    const userData = {
        name: name,
        email: email,
        phone: phone,
        role: role,
        username: username,
        password: password
    };
    try {
        const response = await fetch(url, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(userData),
            credentials: 'include'
        });

        if (!response.ok) {
            const errorMessage = await response.text();
            throw new Error(`Failed to create user: ${errorMessage}`);
        }

        const result = await response.json();
        console.log('User creation successful:', result);
        return result;
    } catch (error) {
        console.error('Error creating user:', error);
    }
}
```

Available Endpoints

/create-user/
Requires:

name: str
email: str
phone: Optional[str] = None
role: str
username: str
password: str
credentials (handled via cookie)
Returns:

message: str
status code 200 on success
status code 403 on failure
/fetch-user/
Requires:

username: str
password: str
Returns:

message: str
status code 200 on success
status code 403 on failure
/delete-user/
Requires:

credentials
Returns:

message: str
status code 200 on success
status code 403 on failure
/fetch-all-users/
Requires:

credentials
Returns:

message: str
all_users: list containing name: str, email: str
status code 200 on success
status code 403 on failure
Classes

ShiftMember
shift_id: str
uid_user: str
attendance: bool
wished: bool
activemember: bool
Shift
uid_shift: str
start_time: datetime
end_time: datetime
wished_shift_members: List[ShiftMember]
actual_shift_members: List[ShiftMember]
active: bool
description: str
credentials
Calender
shifts: List[Shift]
month: str
year: str
Shift Related Endpoints

/create-shift/
Requires:

start_time: datetime
end_time: datetime
wished_shift_members: List[ShiftMember]
actual_shift_members: List[ShiftMember]
description: str
credentials
Returns:

status code 200 on success
status code 403 on failure
/fetch-shift/
Required:

shift: Shift (only uid_shift needs to be filled)
credentials
Returned:

shift: Shift
status code 200 on success
status code 403 on failure
/fetch-shifts-for-month/
Required:

date: date
credentials
Returns:

calender: Calender
status code 200 on success
status code 403 on failure
/delete-shift/
Required:

shift: Shift
credentials
Returns:

status code 200 on success
status code 403 on failure