# Welcome to the icg2022-final-project wiki!

## Crane Control

Besides the basic controls in Project B (https://github.com/HaoYangHsu/icg2022-project-b/wiki), there is another degree of freedom for the hook, which is the rotation in the vertical direction. The anchor of the joints connecting to the top of the hook is on a rotator, which is placed in the trolly. As the angular motions of the joints are limited, the rotation of the rotator will cause the the hook and the container connected to rotate altogether.

<img src="https://user-images.githubusercontent.com/101795156/172622260-2140de20-c71d-48ba-80e6-f329c71eb65c.png" alt="image" width="500"/>

Now the hook will generate four configurable joints to connect a container. It will see the tag of the detected gameObject, so only containers can be connected.   

We will get the size of the detected object's box collider to determine the positions of connected anchors. Four joints will connect to the container's four corners. As the connected anchor is calculated from the object's local transform, no other vector manipulation is needed.     

            var joint0 = this.gameObject.AddComponent<ConfigurableJoint>();
            var joint1 = this.gameObject.AddComponent<ConfigurableJoint>();
            var joint2 = this.gameObject.AddComponent<ConfigurableJoint>();
            var joint3 = this.gameObject.AddComponent<ConfigurableJoint>();

            Vector3 ContainerHalfSize = m_DetectedObject.GetComponent<BoxCollider>().size / 2.0f;

            AnchorPos[0] = new Vector3(ContainerHalfSize.x
                , ContainerHalfSize.y, ContainerHalfSize.z);
            AnchorPos[1] = new Vector3(-ContainerHalfSize.x
                , ContainerHalfSize.y, ContainerHalfSize.z);
            AnchorPos[2] = new Vector3(-ContainerHalfSize.x
                , ContainerHalfSize.y, -ContainerHalfSize.z); 
            AnchorPos[3] = new Vector3(ContainerHalfSize.x
                , ContainerHalfSize.y, -ContainerHalfSize.z);



