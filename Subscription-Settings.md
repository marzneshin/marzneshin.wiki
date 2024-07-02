## Subscription rules
![image](https://github.com/khodedawsh/marzneshin/assets/156741006/952bc902-cc63-4b3f-aebd-b25ebebf2bb0)

Subscription rules determine how the subscription endpoint would correspond to different user-agents; each rule consists of a regex pattern to be matched on the user-agent and the result to be returned.
rules are tried from top to bottom respectively until one matches the request.
in case none of the rules match, the response would be empty.

## Other settings
![image](https://github.com/khodedawsh/marzneshin/assets/156741006/befef225-5120-4c15-ab34-247994a7b88b)

if `Template on Acceptance` is set to true, the subscription endpoint would return the html template in case `Accept: text/html` is in request headers. 