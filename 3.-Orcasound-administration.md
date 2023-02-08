  
# Care & feeding of Orcasound's live-listening web app

* Production URL = [live.orcasound.net](live.orcasound.net)
* Beta-testing URL = [beta.orcasound.net](beta.orcasound.net)
* Development URLs
  * [dev.orcasound.net](dev.orcasound.net)
  * [v3.orcasound.net](v3.orcasound.net)

## How-to: add or adjust a node in the network

  * Add intro.html file to S3/orcasite bucket
  * [Add feed to live. or beta.orcasound.net](https://github.com/orcasound/orcasite/wiki/Administration-guide#how-to-add-a-node-in-a-live-network)
  * Add node and associated assets to Orcasound site(s), e.g. Portfolio/Project on Wordpress or new project page within [orcahome](https://github.com/orcasound/orcahome)
  * Add node to ML pipeline, e.g. OrcaHello (new instance, modify OrcaHello Moderator UI's location filter dropdown?)
  * Add display of new node in Google Analytics viz, e.g. [Orcasound user data dashboard](https://www.orcasound.net/orcasound-user-data-dashboard/)