The Authorization Service is a new, policy-based approach to providing authorization for services in the T1 ecosystem that don't need to use the Adama authorization model.

The basic components of the new service are:

* **Service** - owner/manager of the resources.
* **Resource** - entity for which access is being granted.
* **Subject** - recipient of resource access. Needs to be associated with an existing authenticated subject (e.g., Adama user).
* **Permission** - level of resource access. Defined by the service and not limited to CRUD.
* **Access** - `allow` or `deny`.
* **Policy** - defines a set of permissions for one or more resources associated with a specific service.
* **Role** - a collection of one or more policies. Subjects are assigned roles to give them the permissions defined in the role's policies.

## Additional Documentation:

* [Policies](https://github.com/MediaMath/auth.go/wiki/Authorization-Service-%E2%80%94-Policies)
* [Roles](https://github.com/MediaMath/auth.go/wiki/Authorization-Service-%E2%80%94-Context-Roles)
* [Subjects](https://github.com/MediaMath/auth.go/wiki/Authorization-Service-%E2%80%94-Subjects)
* [Policy Evaluation Rules](https://github.com/MediaMath/auth.go/wiki/Authorization-Service-%E2%80%94-Policy-Evaluation-Rules)
* [Authorization Requests](https://github.com/MediaMath/auth.go/wiki/Authorization-Requests)
* [Response Codes](https://github.com/MediaMath/auth.go/wiki/Response-Codes)

## Example:

Below is a sample of how the Authorization Service might be applied to Changes, the change/event-logging service.

### Create a Policy

**SAMPLE REQUEST:**

     POST $API_BASE/authorization/v1.0/policies

JSON formatted (`Content-Type: application/json`) POST body parameters:

    {
        "name": "PAO 4 Consume",
        "description": "pao-t1db-x2-keryxp-4 Consume",
        "service": "changes",
        "resources": ["pao-t1db-x2-keryxp-4"],
        "access": "allow",
        "perms": ["consume"]
    }

Returns a policy_id

---

### Create a Role

**SAMPLE REQUEST:**

     POST $API_BASE/authorization/v1.0/roles

JSON formatted (`Content-Type: application/json`) POST body parameters:

    {
        "role_description": "PAO 4 Admin",
        "policies": ["68e56b51-dee0-49e3-bae7-c8f7a9d81c22","6c8d5f4e-aca2-4175-82d2-fcc90b98f659"]
    }

Returns a role_id

---

### Assign a Role to a Subject

**SAMPLE REQUEST:**

     POST $API_BASE/authorization/v1.0/subjects

JSON formatted (`Content-Type: application/json`) POST body parameters:

    {
        "subjectname": "3y8nkpzrhbb7e3dr8p8awp62",
        "subject_type": "mashery",
        "roles": ["6cdfd79d-4a9b-4131-bd30-1a1c9f984b2f","507fc467-3759-403e-8d17-8d72ab35edec"]
    }

Returns a subject_id
