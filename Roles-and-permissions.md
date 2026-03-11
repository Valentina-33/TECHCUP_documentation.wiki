The TECHCUP Football Platform uses a role-based access control model to regulate user interactions with the system. Each role has specific permissions that determine which functionalities can be accessed.

These permissions ensure that users can only perform actions appropriate to their responsibilities within the tournament management process.

## Roles and permissions matrix

## Roles and Permissions Matrix

| Functionality | Participant | Captain | Organizer | Referee | Administrator |
|---------------|------------|--------|-----------|---------|---------------|
| Register account | ✓ | ✓ | ✓ | ✓ | ✓ |
| Log in to platform | ✓ | ✓ | ✓ | ✓ | ✓ |
| Create sports profile | ✓ | ✓ | | | |
| Set availability as player | ✓ | ✓ | | | |
| Respond to invitations | ✓ | ✓ | | | |
| View tournament information | ✓ | ✓ | ✓ | ✓ | ✓ |
| Create team | | ✓ | | | |
| Configure team | | ✓ | | | |
| Search players | | ✓ | | | |
| Invite players | | ✓ | | | |
| Upload payment proof | | ✓ | | | |
| Define team lineup | | ✓ | | | |
| Create tournament | | | ✓ | | |
| Configure tournament | | | ✓ | | |
| Review payment proofs | | | ✓ | | |
| Register match results | | | ✓ | | |
| View assigned matches | | | | ✓ | |
| Manage roles and permissions | | | | | ✓ |
| Monitor audit logs | | | | | ✓ |

## Relationship with use case diagrams

The permissions described above correspond to the interactions illustrated in the use case diagrams included in the project documentation.

Each role interacts with the system according to the permissions defined in the roles and permissions matrix.