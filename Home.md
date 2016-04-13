Welcome to the cloudcmd wiki!

Here is main information about Cloud Commander and development process.

## OSC Fork branching rules

We fork cloud commander and have master with latest tag at v5.3.1.

    git checkout v5.3.1
    git checkout -b osc-5.3.1

We add our modifications to the osc-5.3.1 branch and we are ready to tag an "osc specific release" and we tag it like this:

    git tag -a v5.3.1-osc.1 -m "tag stable release of osc's cloud commander"

After a few more changes we tag again

    git tag -a v5.3.1-osc.2 -m "tag second stable release of osc's cloud commander"

Now Cloud Commander has ben updated with a new tag v5.4.0 and we want to update our branch with the new changes - so we are going to do a merge from that new tag. We do this first:

    git checkout osc-5.3.1
    git checkout -b osc-5.4.0

Of course, we might find that cloud commander's new version has diverted so much it is easier to clone our new development branch from the master and re-apply the changes to it. In that case we can just delete the osc-5.4.0 branch and re-create it from the master:

    git checkout v5.4.0
    git checkout -d osc-5.4.0
    git checkout -b osc-5.4.0

If we need to continue development on changes with the osc-5.3.1 we can do that:

    git checkout osc-5.3.1
    git tag -a v5.3.1-osc.3 -m "tag third stable release of osc's cloud commander"

Once the merge of v5.4.0 into osc-5.4.0 branch has been tested and works, we can tag a new version and optionally delete our osc-5.3.1 branch:

    git checkout osc-5.4.0
    git tag -a v5.4.0-osc.1 -m "tag fourth stable release of osc's cloud commander"
    git branch -d osc-5.3.1 # no longer need this

So that means all of our osc branches are as follows:

    $ git tag | grep osc
    v5.3.1-osc.1
    v5.3.1-osc.2
    v5.3.1-osc.3
    v5.4.0-osc.1

