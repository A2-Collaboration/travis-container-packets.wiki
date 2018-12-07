The Travis configuration in the `.travis.yml` files for the different branches contains not only what is needed to run the build script, but also a `deploy:` section to automatically deploy the created archives as a Github release ([Travis doc](https://docs.travis-ci.com/user/deployment/releases)). In order to deploy and therefore change the Github releases, Travis needs to get access to the repository. To do so you can create a personal access token with Github in the [settings](https://github.com/settings/tokens). When a [new token](https://github.com/settings/tokens/new) is created, you need to select the scopes "repo_deployment" and "public_repo" to grant access for deployments and hit Generate at the bottom of the page.

Since the access token can be used to alter releases, it's not a good idea to add it in plain text to your Travis configuration. Using ruby you can install a gem called `travis` to manage various settings and other useful things for interactin with Travis CI. Install it with

    gem install travis

What you want to do is to encrypt your access token that no harm can be done with what you publicly publish. Once you generated your personal access token, copy the string and use the `travis` gem to encrypt it:

    echo $ACCESS_TOKEN | travis encrypt -r A2-Collaboration/travis-container-packets

This prints something like "Please add the following to your .travis.yml file:" in your terminal. The shown section starting with `secure: "YOUR_ENCRYPTED_KEY"` goes into the `deploy: api_key:` section of the `.travis.yml` in order to securely access and upload the created container packet release.