The following is a general vision for how the ARA cvmfs space would be used by developers and end users. It can be visualized using the flow chart below:

![Workflow Vision](workflow_vision.jpg)

The expected workflow then goes something like this:

Developers will interact with AraSim and AraRoot via GitHub for any code changes, and some subset of the developers along with IceCube IT folks will maintain a repository containing build scripts which download, install, and compile all of the ARA software plus dependencies. The latest version of this will be continuously available in some “trunk” space on cvmfs for the developers and users who need the bleeding-edge features. Then occasionally, when the collaboration decides the software is in a stable state or when an analysis is completed, the “trunk” version of the software stack will be frozen into a specific version. From that point on, that version including set versions of all the dependencies, will be available for users looking to reproduce results. The latest released version would probably also be a good set for most users to use by default. Each version (including trunk) would have some setup script that can be run to set all the library paths and ensure that version’s software is being pointed to.


Currently I expect the cvmfs directory on the user side to look something like the following:
```
cvmfs/ara.opensciencegrid.org/
  trunk/
    setup.sh
    RHEL_7_x86_64/
      [Bleeding-edge ARA software stack]
    Ubuntu_18.04_x86_64/
      [Bleeding-edge ARA software stack]
    ...
  v1.0/
    setup.sh
    RHEL_7_x86_64/
      [Frozen ARA software stack]
    Ubuntu_18.04_x86_64/
      [Frozen ARA software stack]
    ...
  v1.1/
    setup.sh
    RHEL_7_x86_64/
      [Frozen ARA software stack]
    Ubuntu_18.04_x86_64/
      [Frozen ARA software stack]
    ...
  ...
```


To achieve this, the GitHub repository will end up looking something like this:
```
cvmfs/
  ara.opensciencegrid.org/
    trunk/
      setup.sh
    v1.0/
      setup.sh
    v1.1/
      setup.sh
    ...
  builders/
    buildall.sh
    trunk/
      build.sh
    v1.0/
      build.sh
    v1.1/
      build.sh
    ...
```
where each `build.sh` is responsible for downloading, compiling, and installing the "ARA Software Stack" into the corresponding directory in `ara.opensciencegrid.org`, and `buildall.sh` handles running all the `build.sh` scripts for automation purposes. The `setup.sh` scripts handle setting library locations for users wanting to use the software.