<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Poppy Playtime Mobile 3D</title>
    <style>
        body { margin: 0; overflow: hidden; background: #000; touch-action: none; }
        canvas { display: block; }
        
        /* Стили для джойстика */
        #joystick-container {
            position: absolute;
            bottom: 50px;
            left: 50px;
            width: 100px;
            height: 100px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        #joystick-knob {
            width: 50px;
            height: 50px;
            background: #fff;
            border-radius: 50%;
            opacity: 0.8;
        }
        #ui-text {
            position: absolute;
            top: 20px;
            width: 100%;
            text-align: center;
            color: red;
            font-family: 'Courier New', Courier, monospace;
            font-size: 20px;
            text-shadow: 2px 2px #000;
            pointer-events: none;
        }
    </style>
</head>
<body>

    <div id="ui-text">БЕГИ ОТ НЕГО</div>
    <div id="joystick-container">
        <div id="joystick-knob"></div>
    </div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

    <script>
        // --- НАСТРОЙКА СЦЕНЫ ---
        const scene = new THREE.Scene();
        scene.fog = new THREE.Fog(0x000000, 1, 12); // Мрачный туман

        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.shadowMap.enabled = true; // Включаем тени
        document.body.appendChild(renderer.domElement);

        // --- СВЕТ (Фонарик игрока) ---
        const flashlight = new THREE.SpotLight(0xffffff, 2, 15, Math.PI / 4, 0.5);
        flashlight.castShadow = true;
        scene.add(flashlight);
        scene.add(flashlight.target);

        // Общий слабый свет
        const ambient = new THREE.AmbientLight(0x222222);
        scene.add(ambient);

        // --- ОКРУЖЕНИЕ ---
        // Пол (плитка)
        const floorGeo = new THREE.PlaneGeometry(20, 100);
        const floorMat = new THREE.MeshStandardMaterial({ color: 0x111111, roughness: 0.1 });
        const floor = new THREE.Mesh(floorGeo, floorMat);
        floor.rotation.x = -Math.PI / 2;
        floor.receiveShadow = true;
        scene.add(floor);

        // Стены
        const wallMat = new THREE.MeshStandardMaterial({ color: 0x333333 });
        const wallLeft = new THREE.Mesh(new THREE.BoxGeometry(1, 10, 100), wallMat);
        wallLeft.position.set(-5, 5, 0);
        scene.add(wallLeft);

        const wallRight = new THREE.Mesh(new THREE.BoxGeometry(1, 10, 100), wallMat);
        wallRight.position.set(5, 5, 0);
        scene.add(wallRight);

        // --- ВРАГ (ХАГГИ) ---
        const huggyGroup = new THREE.Group();
        const body = new THREE.Mesh(new THREE.BoxGeometry(0.8, 2.5, 0.5), new THREE.MeshStandardMaterial({color: 0x0000ff}));
        body.castShadow = true;
        huggyGroup.add(body);
        
        const head = new THREE.Mesh(new THREE.BoxGeometry(1, 0.8, 0.6), new THREE.MeshStandardMaterial({color: 0x0000ff}));
        head.position.y = 1.7;
        huggyGroup.add(head);

        huggyGroup.position.set(0, 1.25, -15);
        scene.add(huggyGroup);

        camera.position.y = 1.7;

        // --- УПРАВЛЕНИЕ (ДЖОЙСТИК) ---
        let moveX = 0, moveZ = 0;
        const knob = document.getElementById('joystick-knob');
        const container = document.getElementById('joystick-container');

        container.addEventListener('touchstart', handleTouch);
        container.addEventListener('touchmove', handleTouch);
        container.addEventListener('touchend', () => {
            knob.style.transform = `translate(0px, 0px)`;
            moveX = 0; moveZ = 0;
        });

        function handleTouch(e) {
            const touch = e.touches[0];
            const rect = container.getBoundingClientRect();
            const centerX = rect.left + rect.width / 2;
            const centerY = rect.top + rect.height / 2;
            
            let dx = touch.clientX - centerX;
            let dy = touch.clientY - centerY;
            
            const dist = Math.sqrt(dx*dx + dy*dy);
            const maxDist = 40;
            
            if (dist > maxDist) {
                dx *= maxDist / dist;
                dy *= maxDist / dist;
            }
            
            knob.style.transform = `translate(${dx}px, ${dy}px)`;
            moveX = dx / maxDist;
            moveZ = dy / maxDist;
        }

        // --- ИГРОВОЙ ЦИКЛ ---
        function animate() {
            requestAnimationFrame(animate);

            // Движение игрока
            camera.position.x += moveX * 0.1;
            camera.position.z += moveZ * 0.1;
            
            // Фонарик следует за камерой
            flashlight.position.copy(camera.position);
            flashlight.target.position.set(camera.position.x, camera.position.y, camera.position.z - 5);

            // Хагги преследует игрока
            const angle = Math.atan2(camera.position.x - huggyGroup.position.x, camera.position.z - huggyGroup.position.z);
            huggyGroup.position.x += Math.sin(angle) * 0.04;
            huggyGroup.position.z += Math.cos(angle) * 0.04;
            huggyGroup.rotation.y = angle;

            // Проверка столкновения
            if (camera.position.distanceTo(huggyGroup.position) < 1.5) {
                document.getElementById('ui-text').innerText = "ПОЙМАН!";
                camera.position.set(0, 1.7, 0); // Респаун
                huggyGroup.position.set(0, 1.25, -15);
            }

            renderer.render(scene, camera);
        }

        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        animate();
    </script>
</body>
</html>


