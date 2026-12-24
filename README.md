# EnterpriseOps-Gym procedures as skills

Skills for testing how an agent finds and follows company procedures through a tool registry.

The text comes from the task policies in [EnterpriseOps-Gym](https://github.com/ServiceNow/EnterpriseOps-Gym) by ServiceNow, licensed under Apache 2.0 (see `LICENSE`). This is not a ServiceNow project.

**Changes made:** a script cut the most common policy of each department (HR, IT support, customer service, Microsoft Teams) at its own headings into one skill per procedure, and put the rules that apply to every procedure into one `general-rules` skill per department. It added a title, a description and a pointer to the general rules. The rest of the wording is unchanged.

## Test company skills

The eight skills in `test-company/` do not come from EnterpriseOps-Gym. They were written for an invented company, to test how an agent uses skills and tools it finds in a registry.
