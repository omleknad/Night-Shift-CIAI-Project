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

**Predict.** If the Service selector matched no Pods, what would you expect to find in its list of ready endpoints? It would find an empty list as there are no pods that the Service could send the request to.

| Check | What I observed |
| --- | --- |
| Deployment readiness and image tag | rollout status reported "deployment catalogue successfully rolled out" while both Pods have the image museum-catalogue:v1. |
| Catalogue Service type, port and target port | Service catalogue is type ClusterIP (cluster IP 10.100.135.92, no external IP), port 80/TCP, target port http (container port 8080). |
| Pod labels and the Service selector that matched them | Both Pods contain the same label app=catalogue and the Service selector app=catalogue was used to match the labels. |
| Each ready Pod address and its matching Service endpoint address | Pod hkg6q at 10.42.0.6 and Pod tb8mh at 10.42.0.7 and EndpointSlice catalogue-nzn7x lists exactly 10.42.0.7 and 10.42.0.6 on port 8080. |

## 3. Give the invited researcher access

**Predict.** Who can create an account? Which address should receive the sign-in response, and which path should open next when the researcher starts from the PDF bookmark? Only an administrator can create users because visitors cannot sign up. The OAuth should handle the sign in response and the sign in should open the pdfs that the user is allowed to access.

| Check | What I observed |
| --- | --- |
| Pool invitation policy, guest status and action that made the account ready | The invitation policy is "AllowAdminCreateUserOnly": true while guest status is CONFIRMED. The action that made the account ready was admin-set-user-password --permanent.|
| Registered client grant, scopes and callback | Upon running describe-user-pool-client, it gave Grant: code, scopes: openid, email and callback: http://127.0.0.1:18080/oauth2/callback  |
| Gate readiness and Service types for the gate and catalogue | Both Services are shown to be ClusterIP and also contain no external-IP showing that both are strictly internal. Rollout status also shows that museum-gate successfully rolled out meaning that the gate is ready. |
| Direct PDF request in an empty profile, including the first response and sign-in path | The direct pdf request was redirected to http://127.0.0.1:14566/cognito-idp/oauth2/authorize and both returned a status of HTTP 302. After this the browser was directed to a sign-in page.|
| Incorrect password, including the outcome and whether the PDF was accessible | "Incorrect username or password", after attempting it remained on the sign-in page and the PDF was not accessible.  Furthermore, a 400 HTTP status was sent showing a bad request.|
| Successful sign-in, including the callback path, final path and document status | Upon login, an HTTP 302 status was returned meaning that the login was successful. Furthermore, the gate received an authorization code as seen from http://127.0.0.1:18080/oauth2/callback receiving an HTTP 302 status too, field-card.pdf finally returned HTTP status 200 meaning the PDF was sent to the browser |
| PDF response headers (`Content-Type`, `X-Catalogue-Release`) and one detail read from the field card | application/pdf and v1 respectively. The one detailed from the field card shows that the Catalogue number is Q.17.04, the sheet size is 210 x 148mm, folded with ink and coloured pencil on paper. |

Which request did the browser send to Floci? Which request did the gate send from inside Kubernetes? Explain how the token issuer and the token exchange endpoint appear in your configuration.  The browser sent a request to sign-in as the browser redirected to the Floci Cognito sign-in at /cognito-idp/oauth2/authorize and loaded the login page so that the user can verify their identity. Essentially, the gate's request was to exchange the authorization code for access tokens at http://floci:4566/cognito-idp/oauth2/token. This is not seen within the network panel because this exchange is between Floci and the pod meaning it is not visible to the browser. Furthermore, the JWKS was taken from Floci by the gate. Lastly, the token endpoint (http://floci:4566/cognito-idp/oauth2/token) is the place where the token exchange happens while the token issuer (http://127.0.0.1:14566/@POOL_ID@) is the one that is responsible for giving the token that is verified by the gate.

## 4. Publish and restore an edition

| Stage | Predicted image and visitor outcomes | Observed Pod image and Deployment revision | Index edition and signed-in PDF status / release header | Fresh visitor status and destination path |
| --- | --- | --- | --- | --- |
| Initial release | Initial pods run museum-catalogue:v1 and visitor either gets PDF or signs in depending if visitor is already signed in or is new | museum-catalogue v1 and rollout history shows REVISION 1. | Private collections catalogue v1, signed-in PDF status is HTTP 200 with X-Catalogue-Release: v1|/objects/field-card.pdf got the HTTP 302 status,  then /cognito-idp/oauth2/authorize gave HTTP 302 and lastly, /login sign-in page had an HTTP 200 and the PDF was not served. |
| Update | Pods should run museum-catalogue:v2 and visitor either gets PDF or signs in depending if visitor is already signed in or is new | museum-catalogue v2 and rollout history shows REVISION 1 and 2 with 2 being the current one.  | Private collections catalogue v2, signed-in PDF status is HTTP 200 with X-Catalogue-Release: v2 along with text related to sheltered landing added | After updating, /objects/field-card.pdf got the HTTP 302 status,  then /cognito-idp/oauth2/authorize gave HTTP 302 and lastly, /login sign-in page had an HTTP 200 and the PDF was not served.|
| Rollback | Pods should run museum-catalogue:v1 and visitor either gets PDF or signs in depending if visitor is already signed in or is new | museum-catalogue v1 and rollout history shows REVISION 2 and 3 with 3 being the current one. | Private collections catalogue v1, signed-in PDF status is HTTP 200 with X-Catalogue-Release: v1 along with original text being restored | Upon rollback, /objects/field-card.pdf got the HTTP 302 status,  then /cognito-idp/oauth2/authorize gave HTTP 302 and lastly, /login sign-in page had an HTTP 200 and the PDF was not served. |

Which visitor observation establishes that the earlier edition served the PDF again? Which observation establishes that the bookmark still required sign-in? If the first response after a rollout differed from a later one, describe both. The visitor observation that establishes this is seen from the index showing v1 as well as the original text appearing. After the rollback, the signed-in PDF request returned HTTP 200 with X-Catalogue-Release: v1. This is further supported by the fact that the pods have the first version of the image again. The observation that shows the bookmark still requires sign-in is from the fresh visitor status. Every time upon attempting to access the same bookmark with a fresh visitor, it redirects the user back to the login page and therefore cannot access the PDF. The first response after each rollout already showed the new changes as it already showed the different release versions and PDF changes.

## 5. Clean up and submit

- **Clean checkout.** Give the working directory, guide sections in execution order, and any commands or changes specific to your run. Explain how to regenerate the local configuration. 

Working directory: /mnt/c/Users/ADMIN/ciaiproject/starter, run from an Ubuntu terminal as the commands in the PDF required bash. The sections must be strictly followed from 1 to 5. For my run specifically, I needed to install AWS CLI v2 in Ubuntu, and used single line versions of the commands. To generate the local config, Step 1.2 must be done to create the lab directory, 1.3 and 1.5 are used to setup the local AWS and kubeconfigs. Next, the files from the task folder in the downloaded starter zip do not need to be configured. Specifically, Section 3 no longer needs to change the values of the files of the task folder in the starter zip as the files are already edited. Lastly, step 3.3 randomly generates a cookie meaning the exact same value will not be recreatable but will have the same effect when attempting to run it.

- **Cleanup.** What did the cluster listing and Docker checks show after teardown? The cluster listing showed an empty list showing that the clusters were torn down already. The docker checks showed that there were no containers remaining.
- **AIAS 3 declaration.** State any tool used, its task, how you checked its output, and what you accepted or changed. If you used no AI, say so. 

AI Claude pro was used to check the quality of the answers as well as formatting of the commands to make commands easier to run(ex. changing some of the commands to be runnable on one line). It was also used to quickly summarize the most important pieces of information from some of the command outputs to quickly understand their purpose. It was also used to verify and suggest the values inputted to the task files in Section 3. Afterwards, the commands were run and compared with the expected output stated in the pdf to verify that the commands work as intended.
