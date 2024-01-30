One very legitimate question you might have is whether you should
clone or fork this repository. Let's understand the difference.

First, read
[the difference between forking and cloning a repository on GitHub](https://github.com/orgs/community/discussions/35849).

# When to fork

> [!TIP]
> This is the easy solution, that we recommend for groups that still need
> to learn how to use Git and GitHub a bit.

Because you do not have write access to this repository, cloning it will not be very useful,
as pushes will not be allowed. Forking this repository creates a new remote, that you will be able
to modify however you want. You can also invite other people on your own repository so that they can
collaborate with you.

If you want to suggest changes on our repository, then you can do a
[pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests).

This main issue with GitHub forks is that they are **public**, which means that anybody can read your code.

If you don't want other users to read your code, read the solutions below.

# When to clone

As mentioned above, cloning a repository makes a local copy of it,
that you can easily synchronize with the remote(s).
By default, you cannot push changes to
this remote, because you don't have write access. Therefore, it only makes sense
to clone a repository only when you own that repository, or that you don't need
to share it with anyone else.

**However**, another solution is to clone the repository, and then change the remote URL.
If you change the remote URL to point to another place that **you own**.

In the end, this is similar to
forking this repository, with a remote that does not have to be on GitHub.

# Sharing a private repository with my group

> [!TIP]
> This is the advanced solution, that we recommend for groups that are
> comfortable with Git and that want to have to code stored privately.

If you want to have a private repository with your group, while
being able to synchronize with this repository, then you have multiple solutions.
All of them start by cloning the repository.

The **recommended solution** is to follow this
[guide](https://gist.github.com/0xjac/85097472043b697ab57ba1b1c7530274),
which explains how to create a private repository, that can be synced
relatively easily with a public remote, like a fork.

Otherwise, you can host your repository on another platform,
like the [UCLouvain's Forge](https://forge.uclouvain.be/) or [GitLab](https://gitlab.com/).