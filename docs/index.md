# The JupyterHub Project

JupyterHub is an open source community dedicated to **empowering collaborative computing for everyone, everywhere**.
Our tools give each person in a group their own computing environment for data science, research, and teaching.
**Users** open JupyterLab, RStudio, VS Code, and other tools in their browser, with the software and data they need.
**Administrators** decide who can log in, what tools are available, and what computing and data each user gets.
JupyterHub can run in the cloud, on an HPC system, or on your own servers.

(deploy)=
## Deploy a JupyterHub

Pick the option that fits the size of your group and your infrastructure.
Not sure which one? See [ways to deploy JupyterHub](./deploy.md).

::::{grid} 1 1 3 3
:::{card} The Littlest JupyterHub
:link: https://tljh.jupyter.org
For groups of up to about 100 users on a single server.
The easiest place to start.
:::

:::{card} Zero to JupyterHub
:link: https://z2jh.jupyter.org
For larger groups, on Kubernetes (in the cloud or on your own hardware).
:::

:::{card} JupyterHub Application Docs
:link: https://jupyterhub.readthedocs.io
Install and configure JupyterHub yourself (instead of via a distribution).
Also the reference for logins, user servers, and configuration in any deployment.
:::
::::

% These are project-wide pages that are in the jupyterhub/jupyterhub docs. We may move them here later.
Evaluating JupyterHub?
Read the [Institutional FAQ](xref:jupyterhub#faq:institutional) and see [who uses JupyterHub](xref:jupyterhub#gallery-of-deployments).

## Share runnable code with Binder

The JupyterHub team also maintains Binder, which builds and shares reproducible computing environments.

::::{grid} 1 1 3 3
:::{card} mybinder.org
:link: https://mybinder.org
Turn a Git repository into a live environment that anyone can open in their browser.
A free service run by the JupyterHub team.
:::

:::{card} BinderHub
:link: https://binderhub.readthedocs.io
Run your own Binder service with the software behind `mybinder.org`.
:::

:::{card} repo2docker
:link: https://repo2docker.readthedocs.io
Build a container image from a Git repository.
BinderHub uses repo2docker to build environments.
You can also run repo2docker on its own.
:::
::::

## Get help and get involved

::::{grid} 1 1 3 3
:::{card} 🙋 Get help
:link: ./help.md
Where to ask questions and report bugs.
:::

:::{card} 🌍 Community
:link: ./community.md
Where to chat, meetings, and governance.
:::

:::{card} 🙌 Contribute
:link: ./contribute.md
Ways to help, with or without contributing code.
:::
::::

## Blog posts

The latest JupyterHub posts from [the Jupyter Community Blog](https://blog.jupyter.org/).

:::{listing}
:source: yaml
:path: _data/blog-posts.yml
:display: table
:columns: title,author,date
:sort: date-desc
:limit: 10
:::
