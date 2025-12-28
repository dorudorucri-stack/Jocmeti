<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Halloween Metin2</title>
    <style>
        body { margin: 0; overflow: hidden; background: #1a1a1a; font-family: 'Press Start 2P', cursive; color: white; }
        @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

        /* UI */
        #ui { position: absolute; top: 10px; left: 10px; background: rgba(0,0,0,0.7); padding: 10px; border-radius: 5px; border: 1px solid #FFD700; font-size: 12px; }
        #ui span { color: #FFD700; }

        /* ADMIN PANEL */
        #admin-panel { position: absolute; top: 10px; right: 10px; background: rgba(0,0,0,0.7); padding: 10px; border-radius: 5px; border: 1px solid #FFD700; font-size: 12px; }
        #admin-panel input, #admin-panel button, #admin-panel select { margin: 5px 0; padding: 5px; width: 120px; border-radius: 3px; border: 1px solid #555; background: #333; color: white; }
        #admin-panel button { background: #FFD700; color: black; font-weight: bold; cursor: pointer; }
        
        /* Joystick */
        #joystick-container { position: absolute; bottom: 40px; left: 40px; width: 100px; height: 100px; background: rgba(255,255,255,0.2); border-radius: 50%; }
        #joystick-stick { position: absolute; top: 25px; left: 25px; width: 50px; height: 50px; background: white; border-radius: 50%; }

        /* Action Buttons */
        #controls { position: absolute; bottom: 20px; right: 20px; display: flex; flex-direction: column; gap: 10px; }
        .game-btn { width: 70px; height: 70px; border-radius: 50%; border: 2px solid white; color: white; font-weight: bold; display: flex; align-items: center; justify-content: center; font-size: 10px; text-align: center; }
        #btn-attack { background: rgba(255,0,0,0.6); }
        #btn-sword { background: rgba(0,0,255,0.6); }
        #btn-heal { background: rgba(0,255,0,0.6); } /* New Heal Button */

        /* Loading Screen */
        #loading-screen {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.9); color: white; display: flex;
            flex-direction: column; justify-content: center; align-items: center;
            font-size: 24px; z-index: 1000;
        }
        #loading-bar { width: 80%; max-width: 300px; height: 20px; background: #333; border-radius: 10px; margin-top: 20px; }
        #progress-bar { width: 0%; height: 100%; background: #FFD700; border-radius: 10px; transition: width 0.1s; }
    </style>
</head>
<body>

    <div id="loading-screen">
        Se încarcă lumea... <br>
        (Poate dura câteva secunde)
        <div id="loading-bar"><div id="progress-bar"></div></div>
    </div>

    <div id="ui">
        NIVEL: <span id="lv-display">1</span><br>
        HP: <span id="hp-display">100</span>/<span id="max-hp-display">100</span><br>
        EXP: <span id="exp-display">0</span>/<span id="next-lv-exp-display">100</span><br>
        SABIE: <span id="sword-name">Sabie Neagră</span>
    </div>

    <div id="admin-panel">
        <div style="color:#FFD700; font-size:10px; margin-bottom: 5px;">ADMIN TOOLS</div>
        <input type="number" id="set-lv-input" placeholder="Set Level">
        <button onclick="setAdminLevel()">Set Level</button>
        <select id="sword-select" onchange="setAdminSword()">
            <option value="0">Sabie Neagră</option>
            <option value="1">Lună Plină</option>
            <option value="2">Sabia Nimfei</option>
            <option value="3">Sabie de Bătălie</option>
            <option value="4">Sabia Regească</option>
        </select>
    </div>

    <div id="controls">
        <div id="btn-attack" class="game-btn">ATAC</div>
        <div id="btn-heal" class="game-btn">HP</div>
        <div id="btn-sword" class="game-btn">SCHIMBĂ<br>ARMA</div>
    </div>

    <div id="joystick-container"><div id="joystick-stick"></div></div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script> <script>
        // --- Game State Variables ---
        let scene, camera, renderer, player, mixer, clock;
        let actions = {};
        let activeAction;
        let moveData = { forward: 0, turn: 0 };
        let mobs = []; // Zombi
        let metinStones = []; // Pietre de mormânt ca Metin
        let particles = []; // Particule pentru efecte

        let playerStats = {
            level: 1,
            hp: 100,
            maxHp: 100,
            exp: 0,
            expToNextLevel: 100,
            attackDamage: 10,
            currentSwordIdx: 0
        };

        const swords = [
            { name: "Sabie Neagră", color: 0x333333, baseDmg: 10 },
            { name: "Sabia Lunii Pline", color: 0x90EE90, baseDmg: 20 },
            { name: "Sabia Nimfei", color: 0xDAA520, baseDmg: 35 },
            { name: "Sabia de Bătălie", color: 0x800080, baseDmg: 50 },
            { name: "Sabia Regească", color: 0xFF4500, baseDmg: 80 }
        ];

        // --- Loading Progress Variables ---
        let loadedModels = 0;
        const totalModelsToLoad = 6; // Player, Zombie, Metin, Pumpkin, Gravestone, Sky
        const loadingScreen = document.getElementById('loading-screen');
        const progressBar = document.getElementById('progress-bar');

        // --- Admin Functions ---
        function setAdminLevel() {
            const newLv = parseInt(document.getElementById('set-lv-input').value);
            if (!isNaN(newLv) && newLv > 0) {
                playerStats.level = newLv;
                playerStats.exp = 0;
                playerStats.expToNextLevel = newLv * 100; // Scalare EXP
                playerStats.maxHp = 100 + (newLv - 1) * 20; // Scalare HP
                playerStats.hp = playerStats.maxHp;
                updateUI();
            }
        }

        function setAdminSword() {
            const newSwordIdx = parseInt(document.getElementById('sword-select').value);
            if (!isNaN(newSwordIdx) && newSwordIdx >= 0 && newSwordIdx < swords.length) {
                playerStats.currentSwordIdx = newSwordIdx;
                updatePlayerSwordVisual();
                updateUI();
            }
        }

        // --- Game Initialization ---
        function init() {
            scene = new THREE.Scene();
            scene.fog = new THREE.Fog(0x1a1a1a, 20, 100);
            clock = new THREE.Clock();
            
            camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
            renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.shadowMap.enabled = true; // Activează umbrele
            renderer.shadowMap.type = THREE.PCFSoftShadowMap;
            document.body.appendChild(renderer.domElement);

            // Lumini
            const hemiLight = new THREE.HemisphereLight(0xffffff, 0x444444, 0.5);
            hemiLight.position.set(0, 20, 0);
            scene.add(hemiLight);

            const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
            dirLight.position.set(-10, 30, 10);
            dirLight.castShadow = true;
            dirLight.shadow.mapSize.width = 2048;
            dirLight.shadow.mapSize.height = 2048;
            dirLight.shadow.camera.near = 0.1;
            dirLight.shadow.camera.far = 100;
            dirLight.shadow.camera.left = -50;
            dirLight.shadow.camera.right = 50;
            dirLight.shadow.camera.top = 50;
            dirLight.shadow.camera.bottom = -50;
            scene.add(dirLight);

            // Podea texturată
            const textureLoader = new THREE.TextureLoader();
            textureLoader.load('https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/textures/hardwood2_diffuse.jpg', (texture) => {
                texture.wrapS = texture.wrapT = THREE.RepeatWrapping;
                texture.repeat.set(100, 100);
                const floorMaterial = new THREE.MeshStandardMaterial({ map: texture, roughness: 0.8, metalness: 0.1 });
                const floor = new THREE.Mesh(new THREE.PlaneGeometry(200, 200), floorMaterial);
                floor.rotation.x = -Math.PI / 2;
                floor.receiveShadow = true;
                scene.add(floor);
                updateLoadingProgress();
            });

            // Skybox de Halloween
            const skyTexture = textureLoader.load('https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/textures/cube/Bridge2/px.jpg'); // placeholder
            scene.background = new THREE.CubeTextureLoader()
                .setPath('https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/textures/cube/Bridge2/') // Poți schimba calea pentru Halloween
                .load([ 'px.jpg', 'nx.jpg', 'py.jpg', 'ny.jpg', 'pz.jpg', 'nz.jpg' ], () => {
                    updateLoadingProgress();
                });
            
            // --- Load Player Model (Skeleton) ---
            const gltfLoader = new THREE.GLTFLoader();
            gltfLoader.load('https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/models/gltf/Soldier.glb', (gltf) => { // Placeholder for a real skeleton
                player = gltf.scene;
                player.scale.set(1.5, 1.5, 1.5);
                player.position.y = 0;
                player.castShadow = true;
                player.receiveShadow = true;
                scene.add(player);

                player.traverse((child) => {
                    if (child.isMesh) {
                        child.castShadow = true;
                        child.receiveShadow = true;
                    }
                });

                mixer = new THREE.AnimationMixer(player);
                gltf.animations.forEach(clip => {
                    actions[clip.name] = mixer.clipAction(clip);
                    if (clip.name.includes("Run")) actions['Running'] = actions[clip.name];
                    if (clip.name.includes("Walk")) actions['Walking'] = actions[clip.name];
                    if (clip.name.includes("Idle")) actions['Idle'] = actions[clip.name];
                    if (clip.name.includes("Attack") || clip.name.includes("Punch")) actions['Attack'] = actions[clip.name];
                });

                if (!actions['Idle']) actions['Idle'] = mixer.clipAction(gltf.animations[0]); // Fallback
                if (!actions['Walking']) actions['Walking'] = actions['Idle']; // Fallback
                if (!actions['Running']) actions['Running'] = actions['Walking']; // Fallback
                if (!actions['Attack']) actions['Attack'] = actions['Idle']; // Fallback

                fadeToAction('Idle', 0.2);
                updatePlayerSwordVisual();
                updateLoadingProgress();
            });

            // --- Load Zombie Model (Placeholder) ---
            gltfLoader.load('https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/models/gltf/Horse.glb', (gltf) => { // Using Horse as a placeholder for a zombie
                const zombieModel = gltf.scene;
                zombieModel.scale.set(0.5, 0.5, 0.5);
                zombieModel.position.y = 0; // Adjust for horse model
                zombieModel.castShadow = true;
                zombieModel.receiveShadow = true;

                for (let i = 0; i < 5; i++) { // Spawn 5 zombies
                    createZombie(zombieModel.clone(), gltf.animations);
                }
                updateLoadingProgress();
            });
            
            // --- Load Metin Stone Model (Gravestone) ---
            gltfLoader.load('https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/models/gltf/Gravestone.glb', (gltf) => { // Placeholder
                const gravestoneModel = gltf.scene;
                gravestoneModel.scale.set(2, 2, 2); // Make it a large metin stone
                gravestoneModel.position.y = 0;

                for (let i = 0; i < 3; i++) {
                    createMetinStone(gravestoneModel.clone());
                }
                updateLoadingProgress();
            });

            // --- Load Environment Props (Pumpkins) ---
            gltfLoader.load('https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/models/gltf/Pumpkin.glb', (gltf) => { // Placeholder
                const pumpkinModel = gltf.scene;
                pumpkinModel.scale.set(0.5, 0.5, 0.5);
                pumpkinModel.position.y = 0;

                for(let i=0; i<10; i++) {
                    const p = pumpkinModel.clone();
                    p.position.set(Math.random()*80-40, 0, Math.random()*80-40);
                    scene.add(p);
                }
                updateLoadingProgress();
            });

            setupUIEvents();
            setupJoystick();
            updateUI();
        }

        // --- Loading Progress ---
        function updateLoadingProgress() {
            loadedModels++;
            const progress = (loadedModels / totalModelsToLoad) * 100;
            progressBar.style.width = progress + '%';

            if (loadedModels === totalModelsToLoad) {
                loadingScreen.style.display = 'none';
                animate(); // Start the game loop after all assets are loaded
            }
        }


        // --- UI & Controls Setup ---
        function setupUIEvents() {
            document.getElementById('btn-attack').addEventListener('touchstart', (e) => { e.preventDefault(); doAttack(); });
            document.getElementById('btn-attack').addEventListener('mousedown', doAttack); // For desktop testing

            document.getElementById('btn-sword').addEventListener('touchstart', (e) => { e.preventDefault(); changeSword(); });
            document.getElementById('btn-sword').addEventListener('mousedown', changeSword);

            document.getElementById('btn-heal').addEventListener('touchstart', (e) => { e.preventDefault(); healPlayer(); });
            document.getElementById('btn-heal').addEventListener('mousedown', healPlayer);
        }

        function updateUI() {
            document.getElementById('lv-display').innerText = playerStats.level;
            document.getElementById('hp-display').innerText = playerStats.hp;
            document.getElementById('max-hp-display').innerText = playerStats.maxHp;
            document.getElementById('exp-display').innerText = playerStats.exp;
            document.getElementById('next-lv-exp-display').innerText = playerStats.expToNextLevel;
            document.getElementById('sword-name').innerText = swords[playerStats.currentSwordIdx].name;
            document.getElementById('sword-select').value = playerStats.currentSwordIdx;
        }

        function setupJoystick() {
            const stick = document.getElementById('joystick-stick');
            const joystickContainer = document.getElementById('joystick-container');
            let isDragging = false;
            let startX, startY;

            const handleMove = (e) => {
                if (!isDragging) return;
                e.preventDefault();
                const clientX = e.touches ? e.touches[0].clientX : e.clientX;
                const clientY = e.touches ? e.touches[0].clientY : e.clientY;

                const rect = joystickContainer.getBoundingClientRect();
                let x = clientX - rect.left - 50;
                let y = clientY - rect.top - 50;
                
                const dist = Math.sqrt(x*x + y*y);
                if (dist > 40) { x *= 40/dist; y *= 40/dist; }
                
                stick.style.transform = `translate(${x}px, ${y}px)`;
                
                moveData.forward = -y / 40;
                moveData.turn = -x / 40;

                if (Math.abs(moveData.forward) > 0.1) fadeToAction('Running', 0.2); // Player runs faster
                else fadeToAction('Idle', 0.2);
            };

            const handleEnd = () => {
                isDragging = false;
                stick.style.transform = `translate(0px, 0px)`;
                moveData.forward = 0;
                moveData.turn = 0;
                fadeToAction('Idle', 0.2);
            };

            joystickContainer.addEventListener('touchstart', (e) => { isDragging = true; e.preventDefault(); }, { passive: false });
            joystickContainer.addEventListener('mousedown', (e) => { isDragging = true; e.preventDefault(); }, { passive: false });

            window.addEventListener('touchmove', handleMove, { passive: false });
            window.addEventListener('mousemove', handleMove);

            window.addEventListener('touchend', handleEnd);
            window.addEventListener('mouseup', handleEnd);
        }

        // --- Game Logic ---
        function fadeToAction(name, duration) {
            if (!player || !actions[name]) return; // Ensure player and action exist
            const nextAction = actions[name];
            if (activeAction !== nextAction) {
                if (activeAction) activeAction.fadeOut(duration);
                nextAction.reset().fadeIn(duration).play();
                activeAction = nextAction;
            }
        }

        function createZombie(model, animations) {
            const zombie = {
                model: model,
                mixer: new THREE.AnimationMixer(model),
                hp: 100,
                maxHp: 100,
                attackDamage: 5,
                attackCooldown: 2, // seconds
                lastAttackTime: 0,
                targetPos: new THREE.Vector3(),
                moveSpeed: Math.random() * 0.02 + 0.01, // Slower movement
                isAggro: false, // If player is near
                animations: {}
            };
            
            animations.forEach(clip => {
                zombie.animations[clip.name] = zombie.mixer.clipAction(clip);
                if (clip.name.includes("Walk")) zombie.animations['Walk'] = zombie.animations[clip.name];
                if (clip.name.includes("Idle")) zombie.animations['Idle'] = zombie.animations[clip.name];
                if (clip.name.includes("Attack")) zombie.animations['Attack'] = zombie.animations[clip.name];
            });

            if (!zombie.animations['Idle']) zombie.animations['Idle'] = zombie.mixer.clipAction(animations[0]); // Fallback
            if (!zombie.animations['Walk']) zombie.animations['Walk'] = zombie.animations['Idle'];
            if (!zombie.animations['Attack']) zombie.animations['Attack'] = zombie.animations['Idle'];

            zombie.model.position.set(Math.random() * 80 - 40, 0, Math.random() * 80 - 40);
            zombie.model.castShadow = true;
            zombie.model.receiveShadow = true;
            scene.add(zombie.model);
            mobs.push(zombie);

            zombie.animations['Idle'].play();
        }

        function createMetinStone(model) {
            const metin = {
                model: model,
                hp: 200,
                maxHp: 200,
                position: model.position.set(Math.random() * 80 - 40, 0, Math.random() * 80 - 40)
            };
            metin.model.castShadow = true;
            metin.model.receiveShadow = true;
            scene.add(metin.model);
            metinStones.push(metin);
        }

        function doAttack() {
            if (!player || !actions['Attack']) return;

            actions['Attack'].reset().setLoop(THREE.LoopOnce).play();
            actions['Attack'].clampWhenFinished = true; // Stay at end of animation
            setTimeout(() => { fadeToAction('Idle', 0.2); }, actions['Attack']._clip.duration * 1000);

            const currentDmg = playerStats.attackDamage + swords[playerStats.currentSwordIdx].baseDmg;

            // Attack Mobs
            mobs.forEach(zombie => {
                if (player.position.distanceTo(zombie.model.position) < 5) { // Attack range
                    zombie.hp -= currentDmg;
                    if (zombie.hp <= 0) {
                        scene.remove(zombie.model);
                        mobs = mobs.filter(m => m !== zombie);
                        gainExp(30); // More EXP for zombies
                        // Respawn new zombie
                        gltfLoader.load('https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/models/gltf/Horse.glb', (gltf) => { // Placeholder
                            const newZombieModel = gltf.scene;
                            newZombieModel.scale.set(0.5, 0.5, 0.5);
                            newZombieModel.position.y = 0;
                            createZombie(newZombieModel, gltf.animations);
                        });
                    }
                    createDamageParticle(zombie.model.position, currentDmg, 0xff0000);
                }
            });

            // Attack Metin Stones
            metinStones.forEach(metin => {
                if (player.position.distanceTo(metin.position) < 7) { // Metin range
                    metin.hp -= currentDmg;
                    if (metin.hp <= 0) {
                        scene.remove(metin.model);
                        metinStones = metinStones.filter(m => m !== metin);
                        gainExp(50); // More EXP for metin
                        // Respawn new metin
                        gltfLoader.load('https://cdn.jsdelivr.net/gh/mrdoob/three.js@dev/examples/models/gltf/Gravestone.glb', (gltf) => { // Placeholder
                            const newMetinModel = gltf.scene;
                            newMetinModel.scale.set(2, 2, 2);
                            newMetinModel.position.y = 0;
                            createMetinStone(newMetinModel);
                        });
                    }
                    createDamageParticle(metin.position, currentDmg, 0xffff00);
                }
            });
        }

        function changeSword() {
            playerStats.currentSwordIdx = (playerStats.currentSwordIdx + 1) % swords.length;
            updatePlayerSwordVisual();
            updateUI();
        }

        function updatePlayerSwordVisual() {
            // This is a simplified visual change (color) as actual sword models are complex
            player.traverse((child) => {
                if (child.isMesh && child.material) {
                    child.material.color.setHex(swords[playerStats.currentSwordIdx].color);
                }
            });
        }

        function healPlayer() {
            if (playerStats.hp < playerStats.maxHp) {
                playerStats.hp = Math.min(playerStats.hp + 20, playerStats.maxHp); // Heal 20 HP
                updateUI();
                createDamageParticle(player.position, "+20 HP", 0x00ff00);
            }
        }

        function gainExp(amount) {
            playerStats.exp += amount;
            if (playerStats.exp >= playerStats.expToNextLevel) {
                playerStats.level++;
                playerStats.exp = 0;
                playerStats.expToNextLevel = playerStats.level * 100 + 50; // Next level requires more exp
                playerStats.maxHp = 100 + (playerStats.level - 1) * 20; // Scale HP
                playerStats.hp = playerStats.maxHp;
                playerStats.attackDamage += 5; // Scale damage
                alert("Nivelul tău a crescut la " + playerStats.level + "!");
            }
            updateUI();
        }

        function takeDamage(amount) {
            playerStats.hp -= amount;
            if (playerStats.hp <= 0) {
                playerStats.hp = 0;
                alert("Ai murit! Game Over.");
                // Potențial: resetează jocul sau reload
            }
            updateUI();
            createDamageParticle(player.position, "-" + amount + " HP", 0xff0000);
        }

        // --- Particle System for Damage/Heal ---
        function createDamageParticle(position, text, color) {
            const canvas = document.createElement('canvas');
            const ctx = canvas.getContext('2d');
            canvas.width = 256;
            canvas.height = 128;
            ctx.font = 'Bold 40px Arial';
            ctx.fillStyle = '#' + color.toString(16);
            ctx.textAlign = 'center';
            ctx.fillText(text, canvas.width / 2, canvas.height / 2);

            const texture = new THREE.CanvasTexture(canvas);
            const material = new THREE.SpriteMaterial({ map: texture, transparent: true, opacity: 1 });
            const sprite = new THREE.Sprite(material);
            sprite.position.copy(position).add(new THREE.Vector3(0, 3, 0)); // Above player/mob
            sprite.scale.set(4, 2, 1);
            scene.add(sprite);

            particles.push({ sprite: sprite, timer: 0, life: 1.5 }); // 1.5 seconds life
        }

        // --- Main Game Loop ---
        function animate() {
            requestAnimationFrame(animate);
            const dt = clock.getDelta();

            // Player Update
            if (mixer) mixer.update(dt);
            if (player) {
                const moveSpeed = 5;
                player.rotation.y += moveData.turn * 0.05;
                player.translateZ(moveData.forward * moveSpeed * dt);

                camera.position.lerp(new THREE.Vector3(player.position.x, player.position.y + 10, player.position.z + 20), 0.1);
                camera.lookAt(player.position);
            }

            // Zombie AI and Attack
            mobs.forEach(zombie => {
                zombie.mixer.update(dt);
                const distanceToPlayer = player ? player.position.distanceTo(zombie.model.position) : Infinity;

                if (distanceToPlayer < 15) { // Aggro range
                    zombie.isAggro = true;
                    zombie.model.lookAt(player.position.x, zombie.model.position.y, player.position.z);
                    zombie.animations['Walk'].play();
                    zombie.model.translateZ(zombie.moveSpeed);

                    
# Jocmeti
