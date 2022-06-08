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

Other than the connected anchors, we can set these four joints' parameters to be the same.  

        for (int i = 0; i < m_JointForObjects.Length; i ++)
        {
            m_JointForObjects[i].xMotion = ConfigurableJointMotion.Limited;
            m_JointForObjects[i].yMotion = ConfigurableJointMotion.Limited;
            m_JointForObjects[i].zMotion = ConfigurableJointMotion.Limited;
            m_JointForObjects[i].angularXMotion = ConfigurableJointMotion.Limited;
            m_JointForObjects[i].angularYMotion = ConfigurableJointMotion.Limited;
            m_JointForObjects[i].angularZMotion = ConfigurableJointMotion.Limited;

            var limit = m_JointForObjects[i].linearLimit;
            limit.limit = 5.5f;
            m_JointForObjects[i].linearLimit = limit;

            m_JointForObjects[i].autoConfigureConnectedAnchor = false;
            m_JointForObjects[i].connectedAnchor = AnchorPos[i];
            m_JointForObjects[i].anchor = new Vector3(0f, -0.27f, 0f);
            m_JointForObjects[i].connectedBody = m_DetectedObject.GetComponent<Rigidbody>();


            var ydrive = m_JointForObjects[i].yDrive;
            ydrive.positionDamper = 30f;
            m_JointForObjects[i].yDrive = ydrive;
        }

## Truck 

The containers should be put on a truck. After it detects a container properly unloaded, it will drive away, and a new truck will come to this unloading spot. 

<img src="https://user-images.githubusercontent.com/101795156/172650188-5e5cde0e-629a-4274-bf96-5d500916470e.png" alt="image" width="700"/>

The motion of the truck is determined entirely by the code. As the truck's motion is confined in the z direction, we only need to consider its z position relative to the stop position, `delta_z`. The truck's velocity is constant outside some range, and within that range decelerates before stop and accelerates after a container is placed on. After the truck is moving far away, it will be destroyed and a new one created, which will repeat the same task.  

    void Update()
    {
        if (m_velocity > 0f)
        {
            truck.Translate(m_velocity * Time.deltaTime * Vector3.forward);
            float delta_z = truck.position.z - stop_pos;

            if (Mathf.Abs(delta_z) < stop_acc)
            {
                if (delta_z > 0f)
                {
                    m_velocity += delta_z * Time.deltaTime;
                }
                else if (delta_z > -0.05f)
                {
                    m_velocity = 0f;
                    truck.Translate(0.05f * Vector3.forward);
                }
                else
                {
                    m_velocity = -delta_z / stop_acc * init_velocity;
                }
            }

            else if (delta_z > 150f)
            {
                Destroy(truck.gameObject);
            }
        }
    }

To see whether the container is well unloaded on the truck, there is a function called `CheckIfContain` which determines this. As the truck always aligns with the z direction, we can use their colliders' bounds to easily check.

    bool CheckIfContain(Collider container)
    {
        TrailerEntry = trailer.GetComponent<MeshCollider>();
        var containerBound = container.bounds;
        var trackBound = TrailerEntry.bounds;
        return trackBound.max.x > containerBound.max.x
            && trackBound.max.z > containerBound.max.z
            && trackBound.min.x < containerBound.min.x
            && trackBound.min.z < containerBound.min.z;
    } 

Besides contains in the trailer of the truck, the container should maintain in the place for 5 seconds. Thus we add a timer in the code, and either exiting trigger or outside the bound resets the timer. After well placed for 5 seconds, a small velocity is added (so the `update()` above will be executed), and the parent transform of the container is set to be the truck.

    private void OnTriggerExit(Collider other)
    {
        if (other.gameObject.tag == "block")
        {
            ResetTimer(Color.white);
        }
    }

    private void OnTriggerStay(Collider other)
    {
        if (other.gameObject.tag == "block")
        {
            m_Renderer = trailer.GetComponent<MeshRenderer>();
            if (CheckIfContain(other))
            {
                foreach (Material mat in m_Renderer.materials)
                {
                    mat.color = Color.green;
                }
                t += Time.deltaTime;
                if (t > delayTime)
                {
                    ResetTimer(Color.white);              
                    Destroy(trailer.GetComponent<BoxCollider>());  //turn off triggering

                    m_velocity += 0.5f;
                    other.transform.SetParent(truck);                
                }
            }
            else
            {
                ResetTimer(Color.red);
            }
        }
    }

All the behaviors related to the number of containers unloaded is in the script `Count`. We use `GameObject.FindGameObjectsWithTag`, a handy function to deal with prefabs, to see whether there is a truck in the scene. If a truck's job is completed and so destroyed, the number of containers remained to be unloaded is updated, some points are given to the player, and a new truck is created.  

        getCount = GameObject.FindGameObjectsWithTag("truck");
        int count = getCount.Length;

        if (count == 0)
        {
            ToUnload--;
            Unloaded++;
            score.points += 2000;
            numtxt.text = "Remaining : " + ToUnload.ToString();

            if (ToUnload == 1)
            {
                m_lastTruck.SetActive(true);
            }
            else
            {
                GameObject.Instantiate(m_TruckPrefab);
            }

For the last truck, we add a little animation controlled by codes, for which the last truck will turn and eventually park in a place. The main camera which is originally on the crane will also transform and follow the truck's motion. This functions are included in the script `GameEnding`.      

## Turret
![image](https://user-images.githubusercontent.com/102281396/172675054-891759f0-ded9-4625-a4d4-5487417493da.png)

You will also be able to update/improve the turrets you have, and with each upgrade, you exchange your score for upgrades, and these functions are called whenever you choose to do so.
    public void Range()
    {
      if (Rangelevel < Maxlevel) { 
        if (score.GetComponent<Score>().points >= 1000) {
            
                for (int i = 0; i < m_MyTurrets.Length; i++)
                {
                    m_MyTurrets[i].GetComponent<SphereCollider>().radius *= Rangeupgrade;
                }
                score.GetComponent<Score>().points -= 1000;
                Rangelevel += 1; 
                }
            FX();
        }
    }
    
    public void Heal()
    {
        if (score.GetComponent<Score>().points >= 800 )
        {
            Boat.GetComponent<MyHealth>().Modifyhealth(80);

            var primitiveIns = GameObject.Instantiate(HealFx);
            primitiveIns.SetActive(true);
            primitiveIns.transform.localPosition = new Vector3(Boat.transform.position.x, Boat.transform.position.y+10, Boat.transform.position.z );

            Destroy(primitiveIns,3f);
                
            score.GetComponent<Score>().points -= 800;
        }

    }


    public void Rapidshot()
    {
        if (Rangelevel < Maxlevel)
        {
            if (score.GetComponent<Score>().points >= 2000)
            {
                for (int i = 0; i < m_MyTurrets.Length; i++)
                {
                    m_MyTurrets[i].GetComponent<MyTurret>().ShotInterval /= Rapidupgrade;
                }
                score.GetComponent<Score>().points -= 2000;
             Rapidlevel += 1;
             FX();
            }
            
            
        }   
    }

    public void UpdateMyTurrets()
    {
        m_MyTurrets = GameObject.FindGameObjectsWithTag("MyTurret");
        int TurretsLen = m_MyTurrets.Length;
        //Debug.Log(TurretsLen);

        float ShotInterval = m_MyTurrets[0].GetComponent<MyTurret>().ShotInterval;
        float radius = m_MyTurrets[0].GetComponent<SphereCollider>().radius;

        for (int i = TurretsLenOrigin; i < TurretsLen; i++)
        {
            m_MyTurrets[i].GetComponent<MyTurret>().ShotInterval = ShotInterval;
            m_MyTurrets[i].GetComponent<SphereCollider>().radius = radius;
        }
    }
## Enemies
## Game UI
## 

