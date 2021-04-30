# Docker

Would it be appropriate to run the PIT service in a container?

Yes, that would be a good way to package and isolate the services, and is recommended.

The docker image itself would only need:
* bash
* nginx / fastwrapcgi
* sqlite3

