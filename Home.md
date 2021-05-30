This plugin provides an easy way to add links for GitLab items in Confluence pages. Just paste a GitLab link in Confluence's WYSIWIG editor and the link gets rendered with additional information retrieved via GitLab's REST API:

![Sample](images/GitLab-Links-Sample.png)

The following types of GitLab links are supported:
* Projects
* Commits
* Tags
* Issues
* Merge Requests
* Milestones
* Releases
* Files

If the Confluence user has no permission to access the GitLab resources or the [plugin's requirements](#requirements) are not met then simple GitLab links are rendered instead:

![Simple GitLab Links](images/GitLab-Links-Simple.png)


## Requirements

The plugin uses the username of the currently authenticated Confluence user to access GitLab's REST API in [sudo mode](https://docs.gitlab.com/ee/api/README.html#sudo). So for rendering GitLab links with additional data provided by the GitLab server the following requirements need to be met:
* The users have the same username in Confluence and GitLab. 
* A personal access token - with sudo permission - from a GitLab system administrator is required.

If these requirements are not met then simple GitLab links (without the information provided by the GitLab Server) are rendered.


## Installation

Open Confluence's plugin manager and upload the jar from the [latest release](https://github.com/vaulttec/confluence-gitlab-links/releases/latest) of this plugin.


## Configuration

Open Confluence's Administration Console and select the item `GitLab Links Configuration` from the left sidebar menu. Here the GitLab server URL and a [personal access token](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html) (**with sudo permission**) from a **GitLab system administrator** are specified.

![Config](images/GitLab-Links-Config.png)

If the personal access token is omitted then simple GitLab links (without the information provided by the GitLab Server) are rendered.
