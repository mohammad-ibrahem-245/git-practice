# Engineering Workflow

## What is Agile?

Agile is a way of building software in small steps instead of doing everything at once.

Example:
- Build login first
- Then user profiles
- Then notifications
- Get feedback after each step

Benefits:
- Faster feedback
- Easier to change requirements
- Smaller mistakes

## What is Scrum?

Scrum is a framework teams use to organize Agile work.

Typical week:
1. Team plans tasks
2. Developers work on tasks
3. Daily standup meeting (5–15 min)
4. Review completed work
5. Discuss improvements for next week

Example:
- Monday: Plan tasks
- Tuesday–Thursday: Development
- Friday: Demo and review

## Why do teams use Git?

Git tracks code changes and allows multiple developers to work together.

Benefits:
- Save history of changes
- Restore old versions
- Work on features separately
- Collaborate safely

Example:
- Ali works on login
- Sara works on payments
- Git combines their work

## Why are Pull Requests important?

A Pull Request (PR) is a request to merge code into the main branch.

Benefits:
- Code review
- Catch bugs early
- Improve code quality

Example:
- Developer creates a feature branch
- Opens a PR
- Team reviews code
- Code is merged

## What is CI/CD?

CI/CD automates testing and deployment.

CI (Continuous Integration):
- Runs tests automatically when code is pushed

CD (Continuous Delivery/Deployment):
- Deploys code automatically after tests pass

Benefits:
- Faster releases
- Fewer mistakes
- Consistent deployments

Example:
- Push code to GitHub
- Tests run automatically
- Application is deployed

## How do teams avoid breaking production?

Common practices:
- Use branches
- Create Pull Requests
- Run automated tests
- Review code before merging
- Deploy gradually

Example:
1. Create feature branch
2. Add code
3. Open PR
4. Run tests
5. Merge
6. Deploy safely