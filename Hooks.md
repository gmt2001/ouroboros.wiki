Hooks can be created and run in Ouroboros v1.6.0+

To create a hook, make a directory inside of the `/app/pyouroboros/hooks` directory of the Ouroboros volume with the name of the hook, then create one or more python files with the extension `.py`

For Example: `/app/pyouroboros/hooks/before_self_cleanup/mytask.py`

***

- [before_self_cleanup](#before_self_cleanup)
- [after_self_cleanup](#after_self_cleanup)
- [before_self_update](#before_self_update)
- [after_self_update](#after_self_update)

***

#### before_self_cleanup
Runs when Ouroboros is in _Container_ mode, after a self-update has occurred, but before the old Ouroboros container is removed

Locals:
- _old_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the old Ouroboros container
- _new_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the new Ouroboros container

#### after_self_cleanup
Runs when Ouroboros is in _Container_ mode, after a self-update has occurred, and after the old Ouroboros container is removed

Locals:
- _old_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the old Ouroboros container
- _new_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the new Ouroboros container

#### before_self_update
Runs when Ouroboros is in _Container_ mode, before a self-update occurs, but before the new Ouroboros container is created

Locals:
- _self_name_ - The name that the new container will take on
- _old_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the old Ouroboros container
- _new_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the image that the new container will run

#### after_self_update
Runs when Ouroboros is in _Container_ mode, 30 seconds after self-update occurs

Locals:
- _self_name_ - The name that the new container is using
- _old_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the old Ouroboros container
- _new_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the image that the new container is running
- _new_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the new Ouroboros container