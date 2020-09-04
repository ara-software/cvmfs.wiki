# Running Jupyter Notebooks with CVMFS

> **DISCLAIMER**: This is just some quick documentation of how I was able to get Jupyter notebooks running using python on the trunk version of CVMFS. I can't guarantee that it will work for you, but hopefully it helps as a starting point!

## Step 1: Install Jupyter

Since Jupyter isn't one of the included packages in the CVMFS python installation, we need to install it ourselves. Luckily this is pretty easy (in theory)! After you've sourced the `setup.sh` script, just use `pip` to install it for your user:

```
pip install --user jupyterlab
```

> Note: I'm using `jupyter lab` to run my notebooks rather than `jupyter notebook`. If you only want `jupyter notebook` functionality the probably you just have to `pip install --user notebook` instead of `pip install --user jupyterlab`.

## Step 2: Adjust Environment Variables

The only catch that I've found with running Jupyter through ARA's CVMFS is that the `setup.sh` script calls ROOT's `thisroot.sh` setup script. And in the ROOT setup script it sets the environment variables `$JUPYTER_CONFIG_DIR` and `$JUPYTER_PATH`. Probably they're doing this to be user-friendly and make it easier for Jupyter to find ROOT; but since the directories it chooses are in CVMFS which is read-only, that causes headaches. Setting these variables to the appropriate directories in my home directory (as below) fixed the issue for me, but then again I'm not using ROOT in my notebooks. It's possible that this somehow breaks that ability.

```
export JUPYTER_CONFIG_DIR=$HOME/.jupyter
export JUPYTER_PATH=$HOME/.local/share/jupyter
```

### Automating the process

Since you'll have to set these environment variables every time, and you have to do it _after_ rather than before you run `setup.sh` it probably makes sense to do one of two things: add the setup script and the environment variable setting to your `.bash\_profile` or add a function to your `.bash\_profile` that does it when you're ready. Generally I think the recommended option for things like this would be the second, so I have something like this in my `.bash_profile`:

```
cvmfs () {
    if [ $# -eq 0 ]; then
        local version="trunk"
    elif [ $# -eq 1 ]; then
        local version=$1
    else
        echo "cvmfs: takes up to 1 argument, the version to use"
        return 1
    fi

    echo "Using /cvmfs/ara.opensciencegrid.org/${version}/centos7/setup.sh"
    source "/cvmfs/ara.opensciencegrid.org/${version}/centos7/setup.sh"
    export JUPYTER_CONFIG_DIR=$HOME/.jupyter
    export JUPYTER_PATH=$HOME/.local/share/jupyter
}
```

With that, then after I login and I'm ready to load up the ARA CVMFS, I'll run `cvmfs` and from there I can do my science in Jupyter notebooks!

