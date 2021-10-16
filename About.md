Welcome to the OFPM wiki!

OFPM stands for Open Firewall Policy Manager.

OFPM is a project attempting to create a production ready opensource firewall policy manager. In essence OFPM will be a web application that allows users to request firewall rules (and objects) on a specific firewall where said rule will go through an admin created approval process and finally be deployed onto the firewall automatically.

Proposed Core Components:
* Front-end:
* * Bootstrap5 (HTML5/CSS)
* * Jinja2
* * JavaScript (minimal amount, used as needed) 
* Web Framework: FastAPI (syntax is extremely similar to Flask, [this quickly goes over the two](https://christophergs.com/python/2021/06/16/python-flask-fastapi/))
* * Why [FastAPI](https://betterprogramming.pub/3-reasons-to-switch-to-fastapi-f9c788d017e5)?
* * Also, concurrency and threading is handled by FastAPI natively look at [here](https://fastapi.tiangolo.com/async/) and [here](https://fastapi.tiangolo.com/benchmarks/).
* Back-end: Python 3.10.0
* Database Toolkit: SQLAlchemy (vanilla plain ole SQLAlchemy)
* Database: SQLite (for now until a more production ready database with threading and speed is researched)

Goals:
1. Provide a Simple UI.
2. Provide both Web and REST API access to users, admins, and approvers.
3. Provide customizable approval chains (admin can define the amount of approvals needed).
4. Provide customizable risk levels that match approval chains.

Admin Story:
> Admin creates risk levels (think high/medium/low). Admin assigns risk levels to specific IP address(es) or Subnet(s). Admin creates approval chains (think of approval chain as who has to approve user requests like; Tom's approval chain or Dick's approval chain, and can be nested requiring both Tom and Dick approval). Admin assigns approval chain to risk level (think of low requiring Tom approval, medium requiring Dick approval, and high requiring Tom and Dick nested approval). Approval chains should be modular to the admin. Admin provides info/creds for the firewall in question.

Approver Story:
> Approver looks at it own dedicated approval queue. Approver gets auto assigned a request. Approver is notified of pending request. Approver aproves or denies request.

User Story:
> User creates a firewall request where he/she provides many things like IP address. User is notified of approval/denial of request. If approved User is notified or successful/failed rule creation on firewall.

System Story:
> System takes request from user. System looks up IP addresses in database of IPs (configured by admin). System finds IP in database and notes the risk level assigned to it. System take request and send it to the approval for that specific risk level. System waits for approval/denial. Once approved System will make API call to firewall and return success/failure of api call (with error details if provided). System closes request and notifies user.

Licensing: TBD (most likely GPLv3)