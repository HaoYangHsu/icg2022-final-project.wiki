# Welcome to the icg2022-final-project wiki!

## About

 In this game, you are working as a technician in a harbor who is tasked with unloading cargo ships via operating a crane. However, some raider boats are about to sabotage the supply by destroying the cargo ship, and you must also take the defend the harbor as the harbor has no one else to help you out. Build and upgrade turrets to shoot those boats down and carry out your task till completion.

### Tutorial video: https://www.youtube.com/watch?v=qd0XFNpky-g (in Chinese)

### Play the game through WebGL: https://homepage.ntu.edu.tw/~b08202055/ICG2022_final_project/

![image](https://user-images.githubusercontent.com/102281396/172718214-5b64fdae-f4b5-446d-85ae-3fed4fe269ee.png)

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

All the behaviors related to the number of containers unloaded are in the script `Count`. We use `GameObject.FindGameObjectsWithTag`, a handy function to deal with prefabs, to see whether there is a truck in the scene. If a truck's job is completed and so destroyed, the number of containers that remained to be unloaded is updated, some points are given to the player, and a new truck is created.  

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

For the last truck, we add a little animation controlled by codes, for which the last truck will turn and eventually park in a place. The main camera which is originally on the crane will also transform and follow the truck's motion. These functions are included in the script `GameEnding`.      

## Turret
![image](https://user-images.githubusercontent.com/102281396/172675054-891759f0-ded9-4625-a4d4-5487417493da.png)
These turrets detect incoming enemy ships with a sphere collider set as a trigger and will start targeting them as soon as they come into the range of the sphere collider. If another object is within range, it will ignore it until the one it is currently targeting has been destroyed.


        
       if (Shottime > ShotInterval)
        { Fire();
                Shottime = 0;
            }
            else { Shottime += Time.deltaTime; } 
        }
     }
     public void OnTriggerEnter(Collider boxcollider )
    {
        //Debug.Log("Target");

        if (boxcollider.TryGetComponent<Enemy>(out Enemy enemy))
        {
            if (m_Target == null)
            {  //m_enemies =;
                m_Target = boxcollider.gameObject;
                    istargeting = true;            
            }
            else
            {
               m_Target = null;
              istargeting = false;
            }
        }
    }
    public void OnTriggerStay(Collider boxcollider)
    {
        //Debug.Log("Target");

        if (boxcollider.TryGetComponent<Enemy>(out Enemy enemy))
        {
            if (m_Target == null)
            {
               // m_enemies = GameObject.FindGameObjectsWithTag("enemy");
             //   m_enemies.trans
                m_Target = boxcollider.gameObject;
                istargeting = true;
            }
            else
            {
            }
        }
    }
     void Fire()
    {
        var bullet = GameObject.Instantiate(m_BulletPrefab);
        bullet.transform.position = m_Gun.transform.position;
        bullet.GetComponent<Rigidbody>().velocity = -m_Gun.transform.right * 200;}  }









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
            FX();}
    }
    public void Heal()
    {
        if (score.GetComponent<Score>().points >= 800 )
        {   Boat.GetComponent<MyHealth>().Modifyhealth(80);
            var primitiveIns = GameObject.Instantiate(HealFx);
            primitiveIns.SetActive(true);
            primitiveIns.transform.localPosition = new Vector3(Boat.transform.position.x, Boat.transform.position.y+10, Boat.transform.position.z );
            Destroy(primitiveIns,3f);
            score.GetComponent<Score>().points -= 800; }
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
             FX(); }}  }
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
The boats have their own turrets attached to them. The turrets will target the main boat when in range. They also have a health system attached to register hits by our own turrets. They will catch fire and explode upon being destroyed.

    void explode(){
        Explosion.SetActive(true);
        Destroy(Explosion,5);
        Fire.SetActive(true);
        Fire.transform.localScale = new Vector3(5,5,5);
        Destroy(Fire, 1);
    }
    void OnEnable()
    {
        bang = GetComponent<AudioSource>();
        currenthealth = max_health;
        healthbar.SetMaxHealth(max_health);
        score = GameObject.Find("Scoretext");
    }
    private void Start()
    {
        max_health = currenthealth; 
    }
    public void Modifyhealth(int amount) 
    {
        currenthealth += amount;
 
        healthbar.SetHealth(currenthealth);
    }
    void Update()
    {       if (currenthealth <= 0) 
        {SoundOnce();
         Object.transform.position = new Vector3(this.transform.position.x , this.transform.position.y - (5 * Time.deltaTime), 
         this.transform.position.z);
         Destroy(this.gameObject,1.5f); }
         }
    public void OnCollisionEnter(Collision other)
    {
        if (other.gameObject.tag == "bullet")
        {   Modifyhealth(-10);
            MeshRenderer renderer = Object.GetComponent<MeshRenderer>();
            renderer.material.color = Color.red;
            Invoke("DamageFlash", 0.25f) }
    }
    void DamageFlash() 
    {   MeshRenderer renderer = Object.GetComponent<MeshRenderer>();
        renderer.material.color = Color.white;
    }
    void SoundOnce()
    {   if (!hasplayed){
           bang.Play();
            explode();
            score.GetComponent<Score>().points += pointyield; ;
            hasplayed = true;
        }
    }

These boats are generated by a spawner, and it instantiates enemies at a set rate. It will spawn bulkier and faster boats as you play the game. 

![image](https://user-images.githubusercontent.com/102281396/172687508-fc7aace8-073c-4394-96f3-8ecb212f2d4c.png)


     void Awake ()
     { InvokeRepeating ("GeneratePrimitives", spawn , delay); }
     public void GeneratePrimitives()
     { var primitiveIns = GameObject.Instantiate(m_Enemyboat1);
      primitiveIns.transform.localPosition = new Vector3(this.transform.position.x, transform.position.y, Random.Range(-m_Dimension.x, 
      m_Dimension.y));
      primitiveIns.GetComponent<Health>().currenthealth += HPboost; }


The spawner is called by the `Count` script to have its values changed, and make enemies faster and stronger. 

            if (count == 0){
            ToUnload--;
            Unloaded++;
            score.points += 2000;
            Speedup1(1.1f,10);
            Invoke("Flashtext", 1);
            numtxt.text = "Remaining : " + ToUnload.ToString();
            if (ToUnload == 1)
            {m_lastTruck.SetActive(true);}
            else
            { GameObject.Instantiate(m_TruckPrefab);}
            }




        Each time the truck disappears and gets instantiated, `Speedup1` is called.




        void Speedup1(float time, int HP)
        {   Debug.Log("Speedup!");
           visible = !visible;
            Speed.SetActive(visible) ;
             enemygen.GetComponent<PrimitivesGenerator>().delay /=time ;
        enemygen.GetComponent<PrimitivesGenerator>().HPboost += HP;
        }



## Game UI
![image](https://user-images.githubusercontent.com/102281396/172696151-3c5754a0-d9d9-4b19-b3d4-75b3ef4cbe24.png)
The main menu will let you play the game, select a difficulty mode, or quit the game. All of this is done in one scene, and when play is pressed, `PlayGame()` is called and The camera will switch over to the one used in gameplay, and many other objects will be activated. Each difficulty option is mapped to its own button and will modify the game based on how many containers need to be loaded. There are 3, `easy()`, `Normal()`, and `Hard();` `back()`is called when playing the game and will take you back to the Title Screen by reloading the scene.

        public void PlayGame() {
        this.gameObject.SetActive(false);
        GameCanvas.SetActive(true);
        Enemygen.SetActive(true);
        MenuCam.SetActive(false);
        Topcam.SetActive(true);
        Count.SetActive(true);
        Boat.SetActive(true);
        GameCam.SetActive(true);
        Camcenter.SetActive(true);
        Containers.SetActive(true);  
    }
    public void QuitGame()
    {
        Debug.Log("Quit");
        Application.Quit();
       // UnityEditor.EditorApplication.isPlaying = false;
    }
    public void back() {
        SceneManager.LoadScene(a);
    }
    public void easy() {
       diff.GetComponent<Count>().ToUnload = 3;
        Text DIFFICULTY = difftxt.GetComponent<Text>();
        DIFFICULTY.text = "DIFFICULTY:EASY";
    }
    public void Normal() {
       diff.GetComponent<Count>().ToUnload = 6;
        Text DIFFICULTY = difftxt.GetComponent<Text>();
        DIFFICULTY.text = "DIFFICULTY:NORMAL";
    }
    public void Hard() {
        diff.GetComponent<Count>().ToUnload = 10;
        Text DIFFICULTY = difftxt.GetComponent<Text>();
        DIFFICULTY.text = "DIFFICULTY:HARD";
    }
    public void Optionstoggle() {
        visible = !visible;
        Actions.SetActive(visible);
    }

![image](https://user-images.githubusercontent.com/102281396/172687358-7af1198f-7288-439a-a288-758d426c7e8d.png)
Press `C` on your keyboard to activate the top-down view. This will let you see the current situation from above while also letting you add your own turrets. Click anywhere on the field to generate a turret with `SetTurret` at the cost of some of your points.

    void Update()
    { if (score.GetComponent<Score>().points > energy_required)
      {  if (Input.GetMouseButtonDown(0))
            {   Ray ray = cam.ScreenPointToRay(Input.mousePosition);
                RaycastHit hit;
                if (Physics.Raycast(ray, out hit))
                { SetTurret(hit.point);  }}    }    }
    void SetTurret(Vector3 point)
    {   score.GetComponent<Score>().points -= energy_required;
        float posY = 2f;
        float scalse_factor = (cam.transform.position.y - posY) / (cam.transform.position.y - point.y);
        float posX = cam.transform.position.x + (point.x - cam.transform.position.x) * scalse_factor;
        float posZ = cam.transform.position.z + (point.z - cam.transform.position.z) * scalse_factor;
        var NewTurret = GameObject.Instantiate(TurretPrefabs);
        NewTurret.transform.position = new Vector3(posX, posY, posZ);
        NewTurret.transform.SetParent(Turrets.transform);
        var Manager = Turrets.GetComponent<TurretsManager>();
        Manager.UpdateMyTurrets(); }

![image](https://user-images.githubusercontent.com/102281396/172687451-3d12b27f-2a39-4e5d-8277-dd5a81e8d5e2.png)
In the Game, your interface includes the timer, your score, how many containers need to be unloaded, Health points, turret levels, a shop button, and a button to return to the Main Menu at any point when playing. The shop will have several buttons available for turret upgrades and includes the option to heal your boat. "ToUnload" or "Remaining" indicates how many containers left need to be unloaded. the Timer is your limited time during each game. The Score will be your currency for upgrades and can be generated through destroying boats or successfully unloading containers. On the left side of the screen there are a couple of icons to display the level of each upgrade. `Range` and `Cooldown` can only be upgraded 10 times. Afterwards, the game will not let you upgrade them anymore. All this is managed with the `TurretsManager` script.

## Health
the health bar is made on the Canvas of the game. It is comprised of an image and a slider that controls the fill of the image. `MyHealth` controls the main boat's health, while `Health` controls the enemies' health. When your health goes to 0, it will trigger a game Over and the ship will play an exploding animation and SFX while also blowing up all containers still present within the vicinity.

     void OnEnable()
    {bang = GetComponent<AudioSource>();
        currenthealth = max_health;
        healthbar.SetMaxHealth(max_health); }
     public void Modifyhealth(int amount)
    { currenthealth += amount;
        healthbar.SetHealth(currenthealth);
    }
    void LateUpdate()
    {   if (currenthealth <= 0)
        {  Collider[] colliders = Physics.OverlapSphere(Object.transform.position, radius);
            foreach (Collider proximity in colliders)

            { if ( proximity.gameObject.tag == "block")
                {  Rigidbody rigg = proximity.GetComponent<Rigidbody>();
                   if (rigg != null)
            {rigg.AddExplosionForce(expforce, transform.position, radius); }}}
            SoundOnce();
            badend.SetActive(true);
            Destroy(this.gameObject,1f);}
        currenthealth = Mathf.Clamp(currenthealth, 0, max_health); }


The Healthbar is also controlled by its own script, `Healthbar`.


    public void SetHealth(int health)
    { slider.value = health; }
    public void SetMaxHealth(int health)
    { slider.maxValue = health;
      slider.value = health;}


## Ending

The game overs are triggered when your main boat's health goes to 0, when the timer runs out, or if you drop enough containers into the water so you cannot meet the demand anymore. If you unload enough containers then `GameEnding` will be triggered instead.

    void Start()
    {   DeleteEnemies();
        song = GameObject.Find("Song");
        Destroy(song);
        LIGHT.color = Color.red + Color.blue * 0.3f + Color.green * 0.1f;
        LIGHT.intensity = 0.5f;
        m_camera.clearFlags = CameraClearFlags.SolidColor;
        GameOver.SetActive(true); }
    void DeleteEnemies()
    {   Destroy(enemygen);
        enemies = GameObject.FindGameObjectsWithTag("enemy");
        foreach (GameObject enemy in enemies)
        { Destroy(enemy);  }}

##  Miscellaneous

![image](https://user-images.githubusercontent.com/102281396/172697935-8bbdd71d-24b6-4999-94d4-a05e02e1f0a7.png)
the environment was modeled with low-poly models with compressed textures to maintain performance and a fog effect that scales based on the active camera's distance to avoid rendering faraway objects.
![image](https://user-images.githubusercontent.com/102281396/172698024-27f68551-14cd-4e7b-b0e2-3d9a75692c5e.png)
Bullets used by both enemies and your own turrets are the same, with the exception that the enemies' bullets are triggers while your own bullets are not. This is to prevent your own bullets from interacting with the sphere colliders of enemy turrets, which will otherwise also register as a hit and reduce enemy HP. We want it to hit the boat's colliders exclusively. It will also generate particle effects and noises.


     public void OnCollisionEnter(Collision other)
    {
        //if (other.gameObject.tag=="enemy")
        // {
        bang.Play();
        particle();
        Destroy(this.gameObject);
    }
    void particle() 
    { 
     var _Fire = Instantiate( fx , this.transform.position, this.transform.rotation);
        //_Fire.SetActive(true);
        //_Fire.transform.localScale = new Vector3(8, 8, 8);
        Destroy(_Fire, 0.6f);
    }
![image](https://user-images.githubusercontent.com/102281396/172709857-53ebb610-3ba6-4195-9f10-8ff24bc0a0f0.png)
These birds are also generated via instantiation. It is made with a similar script to `Enemygen`

# Credits
Orville Wilbert: Environments, UI, Turrets, Enemies and enemygen, Healthsystem, Scoring and Container system
Hsu HaoYang: CraneControls,Trucks,Endings,TurretsSystem,UI,Containercounting,Tutorial
