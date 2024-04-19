Example of a JS request to the server:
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

Available endpoints:

- Credentials = cookie... Should parse the users data automatically

## "/create-user/"
### Requires:
  name: str
  email: str
  phone: Optional[str] = None
  role: str
  username: str
  password: str
  + credentials
### Returns:
  message: str
  + status code 200 on success, status code 403 on failure

## "/fetch-user/"
### Requires:
  username: str
  password: str
### Returns:
  message: str
  + status code 200 on succes, status code 403 on failure

## "/delete-user/"
### Requires:
  + credentials
### Returns:
  message: str
  + status code 200 on succes, status code 403 on failure

## "/fetch-all-users/"
### Requires:
  + credentials
### Returns:
  message: str
  all_users: list(name: str, email: str)
  + status code 200 on succes, status code 403 on failure

class ShiftMember(User):
    shift_id: str
    uid_user: str
    attendance: bool
    wished: bool
    activemember: bool

## "/create-shift/"
### requires:
  start_time: datetime
  end_time: datetime
  wished_shift_members: List[ShiftMember]
  actual_shift_members: List[ShiftMember]
  description: str
  + credentials
### Returns
  + status code 200 on succes, status code 403 on failure

## Shift:
  uid_shift: str
  start_time: datetime
  end_time: datetime
  wished_shift_members: List[ShiftMember]
  actual_shift_members: List[ShiftMember]
  active: bool
  description: str
  + credentials

## "/fetch-shift/"
### required:
  shift: Shift (only uid_shift needs to be filled)
  + credentials
### returned:
  shift: Shift
  + status code 200 on succes, status code 403 on failure

## Calender:
    shifts: List[Shift]
    month: str
    year: str

### "/fetch-shifts-for-month/"
## required:
  date: date
  + credentials
## returns:
  calender: Calender
  + status code 200 on succes, status code 403 on failure

### "/delete-shift/"
## required:
  shift: Shift
  + credentials
## returns:
  + status code 200 on succes, status code 403 on failure