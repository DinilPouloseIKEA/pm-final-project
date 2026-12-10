# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** B6 · Driver Alert Notifications
Push alerts on route changes/compliance flags
- **My finalized Must-Haves (after overriding the AI):** ID	Requirement	Rationale
M1	Event-triggered push notifications for route reassignments and critical route changes.	Eliminates dependency on dispatcher calls and messages.
M2	Notifications triggered from successfully synchronized route updates.	Prevents drivers from acting on outdated information.
M3	Clear notification content explaining what changed and whether action is required.	Enables drivers to understand updates without contacting dispatchers.
M4	Direct navigation from the notification to the affected route or stop.	Eliminates unnecessary navigation through multiple screens.
M5	Delivery of critical compliance alerts using existing compliance rules.	Embeds compliance into daily operations without additional administrative effort.
erating in areas with unreliable network connectivity.
M7	Correct driver targeting and duplicate notification prevention.	Prevents irrelevant alerts from creating additional confusion and complexity.
- **What I demoted from Must → Should/Won’t, and why:** M6	Delivery of the latest relevant update when connectivity is restored.	Supports drivers operating in areas with unreliable network connectivity. This is because it needs more effort and the users having less connectivity is minimal

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** It clearly says which features are out, which are edge cases etc

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** yet to find it
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://github.com/DinilPouloseIKEA/pm-final-project/blob/main/04-roadmap/velocity-driver-alerts-prototype.html
