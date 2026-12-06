# The private museum catalogue — individual evidence

Evidence worksheet for *The private museum catalogue* PDF. The section numbers match the handout.

## 1. Start Floci and connect the local clients

**Predict.** How will you check that Floci is healthy? Through the healthcheck and see what status it returns. Which client will show that the cluster exists, and which will show that its node is Ready? The AWS CLI will show that the cluster exists and kubectl will show the node status if it is ready.



| Check | What I observed |
| --- | --- |
| Floci service status and published address | healthy,  127.0.0.1:14566|
| AWS profile, endpoint and initial user pool count | museum-local, http://127.0.0.1:14566, empty initial user pool count because list-user-pools returned an empty list|
| EKS cluster name and status after creation | museum-lab was shown after the list-clusters command and using describe clusters and querying its status got ACTIVE|
| Kubernetes context, API address and node status | museum-local taken from the config current-context and get nodes gives the node status Ready and config view gives the API address https://127.0.0.1:16550 |
| Catalogue image tags available inside the node |crictl images in floci-aws-eks-museum-lab lists museum-catalogue:v1 (275999b23b025, 28.7MB), museum-catalogue:v2 (45c48fa6f1eb6, 28.7MB) and museum-gate:v7.9.0 (ef3e60b0a7db2, 17.7MB), alongside mirrored-coredns-coredns:1.14.1(63e7900ff35e2, 23.5MB), metrics-server:v0.8.1(e76b3f3568b7f, 22.6MB) , pause:3.6 (6270bb605e12e, 301kB)|

Why do AWS CLI and kubectl use different ports on the same laptop? They both use different ports because they talk to different servers. AWS CLI communicated with Floci (127.0.0.1:14566) while kubectl talked with the kubernetes API server (127.0.0.1:16550).

## 2. Connect Nginx to an internal Service

**Predict.** If the Service selector matched no Pods, what would you expect to find in its list of ready endpoints? It would find an empty list as there are no pods that the Server could send the request to.

| Check | What I observed |
| --- | --- |
| Deployment readiness and image tag | … |
| Catalogue Service type, port and target port | … |
| Pod labels and the Service selector that matched them | … |
| Each ready Pod address and its matching Service endpoint address | … |

## 3. Give the invited researcher access

**Predict.** Who can create an account? Which address should receive the sign-in response, and which path should open next when the researcher starts from the PDF bookmark? …

| Check | What I observed |
| --- | --- |
| Pool invitation policy, guest status and action that made the account ready | … |
| Registered client grant, scopes and callback | … |
| Gate readiness and Service types for the gate and catalogue | … |
| Direct PDF request in an empty profile, including the first response and sign-in path | … |
| Incorrect password, including the outcome and whether the PDF was accessible | … |
| Successful sign-in, including the callback path, final path and document status | … |
| PDF response headers (`Content-Type`, `X-Catalogue-Release`) and one detail read from the field card | … |

Which request did the browser send to Floci? Which request did the gate send from inside Kubernetes? Explain how the token issuer and the token exchange endpoint appear in your configuration. …

## 4. Publish and restore an edition

| Stage | Predicted image and visitor outcomes | Observed Pod image and Deployment revision | Index edition and signed-in PDF status / release header | Fresh visitor status and destination path |
| --- | --- | --- | --- | --- |
| Initial release | … | … | … | … |
| Update | … | … | … | … |
| Rollback | … | … | … | … |

Which visitor observation establishes that the earlier edition served the PDF again? Which observation establishes that the bookmark still required sign-in? If the first response after a rollout differed from a later one, describe both. …

## 5. Clean up and submit

- **Clean checkout.** Give the working directory, guide sections in execution order, and any commands or changes specific to your run. Explain how to regenerate the local configuration. …
- **Cleanup.** What did the cluster listing and Docker checks show after teardown? …
- **AIAS 3 declaration.** State any tool used, its task, how you checked its output, and what you accepted or changed. If you used no AI, say so. …
