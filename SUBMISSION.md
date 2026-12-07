# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Terminate one server on purpose and paste the Auto Scaling activity history and a loop of `curl` against the load balancer during the replacement. Did any request fail? What decides how many?

**Your answer:**

I terminated one server while sending requests to the load balancer. AWS started a new server to replace it. Later, the load balancer showed two healthy servers again.

18:46:59 UTC — Auto Scaling took i-079145ba511337ed6 out of service.
18:46:59 UTC — Auto Scaling launched replacement i-04e12343777593e77.

200 200 200 200 200 18:45:46
200 200 200 502 200 18:45:48
200 502 200 502 502 18:45:51
200 502 200 200 502 18:45:53
502 200 200 000 000 18:46:01
200 000 200 200 000 18:46:09
200 200 200 200 200 18:46:12

Yes. 11 failed in the output above. Seven got a 502 error, and four got 000, which means curl got no reply.

### Q2. Show the security groups: why does the instance group allow port 80 from the load balancer's group and not from the world?

**Your answer:**

- Load balancer (clippy-alb-alisha) allows web requests on port 80 from anyone.
- Servers (clippy-web-alisha) allow web requests on port 80 only from the load balancer’s security group.
People visit the load balancer, and it sends their requests to the servers. This keeps people from reaching the servers directly. I tested it: /healthz worked through the load balancer, and the request to the server’s public IP timed out.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

Your handle: alisha (the checks look only at ...-alisha)
PASS  no AWS keys in the repository
== The load balancer ==
PASS  an Application Load Balancer named clippy-alb-<handle> exists, internet-facing and active
PASS  it spans at least 2 availability zones
PASS  target group clippy-web-<handle>: HTTP port 80, health check on /healthz
PASS  health check is fast: interval 30s or less, unhealthy threshold 3 or less
PASS  a listener on port 80 forwards to the target group
== The Auto Scaling group ==
PASS  an Auto Scaling group clippy-web-<handle> exists
PASS  minimum 2, maximum 4 (and desired between them)
PASS  health check type is ELB (a server that fails /healthz is replaced, not just one that is powered off)
PASS  it is attached to the target group
PASS  its servers are spread over at least 2 availability zones
PASS  a target tracking policy on average CPU (target between 30 and 70)
PASS  servers are tagged lab=aws-alb-asg and student=<handle>, and require IMDSv2
== The security groups ==
PASS  the load balancer accepts port 80 from anywhere and nothing else
PASS  the servers accept port 80 ONLY from the load balancer's security group (not from the internet, not by CIDR)
== Use it ==
PASS  at least 2 targets are healthy
PASS  20 requests to the load balancer all answer 200
PASS  the answers come from at least 2 different servers (the version field shows the instance id)
PASS  the activity history shows a server terminated and a replacement launched (you killed one on purpose)

ALL CHECKS PASSED (19/19)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Checking account 686699774218, region us-east-1, handle alisha
PASS  no Auto Scaling group clippy-web-alisha
PASS  no load balancer clippy-alb-alisha (it bills every hour)
PASS  no target group clippy-web-alisha
PASS  no launch template clippy-web-alisha
PASS  no running server tagged lab=aws-alb-asg for you
PASS  no security groups clippy-alb-alisha or clippy-web-alisha

TEARDOWN VERIFIED (6/6) in account 686699774218
