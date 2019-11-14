Since the quickstarters in this repository are Jenkins-based, you can execute them without a provisioning app to experiment with them. Here is how (assuming your project is named `foo`):

1. Ensure that your webhook proxy in `foo-cd` uses an image that has been created from latest `ods-core@master` source code.
2. Ensure that you have the repository `ods-quickstarters` setup in your `OPENDEVSTACK` Bitbucket project, and that there is a `production` branch that contains the latest source code from GitHub.
2. Create the repository you want the quickstarter to fill in the `FOO` Bitbucket project, e.g. name the repository `be-bar`.
3. If you want to trigger builds via webhook, go to "Settings > Webhooks" and enter hook as described in https://www.opendevstack.org/ods-documentation/ods-core/latest/jenkins/webhook-proxy.html#_adding_a_webhook_in_bitbucket.
4. Execute a curl request against the webhook proxy like this (make sure to adjust the values to your use-case):

```
curl "https://webhook-proxy-foo-cd.example.com/build?trigger_secret=SECRET&component=be-java-springboot&jenkinsfile_path=be-java-springboot/Jenkinsfile" -v \
-H 'Content-Type: application/json' \
-d '{"branch":"production","project": "opendevstack", "repository":"ods-quickstarters","env":[{"name":"PROJECT_ID","value":"foo"},{"name":"COMPONENT_ID","value":"be-bar"},{"name":"PACKAGE_NAME","value":"com.example.bar"},{"name":"GIT_URL_HTTP","value":"https://cd_user@bitbucket.example.com/scm/foo/be-bar.git"},{"name":"GIT_URL_SSH","value":"blank"}]}'
```