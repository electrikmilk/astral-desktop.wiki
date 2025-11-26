Astral is a remote reactive system by design. Its containers, UI elements, etc., are all designed to react to remote system events and transform as data on the remote system changes.

It first tries to discover if it can connect to an Astral backend installed on the remote system, all verified by CSRF tokens.

<img width="1409" height="743" alt="Screenshot 2025-11-24 at 14 28 30" src="https://github.com/user-attachments/assets/5416d640-e459-4919-b767-cc55a148b8a4" />

Once it does, the UI reacts and changes the background and icon for the remote, displaying the connection status it has received.

Colorful blobs now fill the background due to the connection status. If there is an error connecting, they turn red.

<img width="1407" height="741" alt="Screenshot 2025-11-24 at 14 28 11 1" src="https://github.com/user-attachments/assets/72d9f0c8-5250-4c8e-8e9b-c6faed309ecc" />

Astral has a beautiful, but also fluid UI design that changes in reaction to context.

Astral is composed of views that consist of elements that can be modeled based on the value of a store, which holds information about the remote system, so reacting to the system not responding with OK, especially in the "Astral way", it is trivial to display the disconnected state or any other state change.

If the system is unable to ping the remote backend, it will clear the desktop view and transition to a health check failed screen, while still preserving open windowed applications. Once it can connect to the backend again, it will return to the connection screen.

<img width="1414" height="742" alt="Screenshot 2025-11-24 at 15 21 31" src="https://github.com/user-attachments/assets/4793f64d-1526-40d3-a1b8-d069aa303711" />