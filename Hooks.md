Hooks can be created and run in Ouroboros v1.6.0+

To create a hook, make a directory inside of the `/app/pyouroboros/hooks` directory of the Ouroboros volume with the name of the hook, then create one or more python files with the extension `.py`

For Example: `/app/pyouroboros/hooks/before_self_cleanup/mytask.py`

***

- [Self Cleanup](#self-cleanup)
  - [before_self_cleanup](#before_self_cleanup)
  - [after_self_cleanup](#after_self_cleanup)
- [Self Update](#self-update)
  - [before_self_update](#before_self_update)
  - [after_self_update](#after_self_update)
- [Depends Container](#depends-container)
  - [before_stop_depends_container](#before_stop_depends_container)
  - [before_start_depends_container](#before_start_depends_container)
  - [before_recreate_hard_depends_container](#before_recreate_hard_depends_container)
  - [after_recreate_hard_depends_container](#after_recreate_hard_depends_container)
- [Container Update](#container-update)
  - [before_update](#before_update)
  - [after_update](#after_update)
- [Misc](#misc)
  - [updates_enumerated](#updates_enumerated)
  - [dry_run_update](#dry_run_update)
  - [notify_update](#notify_update)
  - [before_image_cleanup](#before_image_cleanup)

***

### Self Cleanup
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

***

### Self Update
#### before_self_update
Runs when Ouroboros is in _Container_ mode, before a self-update occurs, but before the new Ouroboros container is created

Locals:
- _self_name_ - The name that the new container will take on
- _old_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the old Ouroboros container
- _new_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the image that the new container will run

#### after_self_update
Runs when Ouroboros is in _Container_ mode, after a self-update occurs

Locals:
- _self_name_ - The name that the new container is using
- _old_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the old Ouroboros container
- _new_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the image that the new container is running
- _new_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the new Ouroboros container

***

### Depends Container
#### before_stop_depends_container
Runs before a container that was marked via _com.ouroboros.depends_on_ or _com.ouroboros.hard_depends_on_ is stopped

Locals:
- _container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the container being stopped

#### before_start_depends_container
Runs before a container that was marked via _com.ouroboros.depends_on_ is started

Locals:
- _container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the container being started

#### before_recreate_hard_depends_container
Runs before a container that was marked via _com.ouroboros.hard_depends_on_ is recreated

Locals:
- _old_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the old container

#### after_recreate_hard_depends_container
Runs after a container that was marked via _com.ouroboros.hard_depends_on_ is recreated

Locals:
- _old_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the old container
- _new_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the new container

***

### Container Update
#### before_update
Runs when Ouroboros is in _Container_ mode, before an update occurs, but before the new container is created

Locals:
- _old_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the old container
- _old_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the outdated image that the old container is running
- _new_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the image that the new container will run

#### after_update
Runs when Ouroboros is in _Container_ mode, after an update occurs

Locals:
- _old_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the old container
- _old_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the outdated image that the old container is running
- _new_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the image that the new container will run
- _new_container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the new container

***

### Misc
#### updates_enumerated
Runs when Ouroboros is in _Container_ mode, after the update list has been enumerated

Locals:
- _updateable_ - A List of entries `(container, current_image, latest_image)` containing the [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the current (outdated) container, and [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the current (outdated) image and the latest image, respectively
- _depends_on_containers_ - A List of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing dependency containers that will be stopped before the updates occur, then started again after the updates conclude
- _hard_depends_on_containers_ - A List of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing hard dependency containers that will be stopped before the updates occur, then recreated (without updating) after the updates conclude

#### dry_run_update
Runs when Ouroboros is in _Container_ mode with dry-run mode enabled, for each container that would of been updated

Locals:
- _container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the current (outdated) container
- _current_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the outdated image that the container is running
- _latest_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the new image that the container can be updated to

#### notify_update
Runs when Ouroboros is in _Container_ mode with monitor-only mode enabled, for each container that needs an update

Locals:
- _container_ - An instance of [Docker.Container](https://docker-py.readthedocs.io/en/stable/containers.html#container-objects) representing the current (outdated) container
- _current_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the outdated image that the container is running
- _latest_image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the new image that the container can be updated to

#### before_image_cleanup
Runs when Ouroboros is in _Container_ mode with the Cleanup option, after an update has occurred, but before the outdated image is removed

Locals:
- _image_ - An instance of [Docker.Image](https://docker-py.readthedocs.io/en/stable/images.html#image-objects) representing the outdated image that is about to be removed