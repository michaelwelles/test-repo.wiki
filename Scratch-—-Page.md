The Authorization Service is a new, policy-based approach to providing authorization for servicesin the T1 ecosystem that don't need to use the Adama authorization model.

The basic components of the new service are:

* **Services** (e.g., Changes) 
* **Resources**
* **Users** - need to be associated with existing authenticated users (e.g., in Adama) 
* **Permissions** - are defined by the Service and not limited to CRUD
* **Access** - `allow` or `deny`
* **Policies** - define a set of permissions for one or more resources associated with a specific service
* **Roles** - collections of one or more policies. Users are assigned roles to give them the permissions defined in the role's policies


Additional Documentatio:


* [Policies](https://github.com/MediaMath/auth.go/wiki/Policies)
* [Context Roles](https://github.com/MediaMath/auth.go/wiki/Context-Roles)
* [Users and Role Assignments](https://github.com/MediaMath/auth.go/wiki/Users-and-Role-Assignments)
* [Policy Evaluation Rules](https://github.com/MediaMath/auth.go/wiki/Policy-Evaluation-Rules)
* [Authorization Requests](https://github.com/MediaMath/auth.go/wiki/Authorization-Requests)
* [Response Codes](https://github.com/MediaMath/auth.go/wiki/Response-Codes)