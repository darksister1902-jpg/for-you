<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3D Rose Bouquet For You</title>
  <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Montserrat:wght@300;500&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      overflow: hidden;
      background: radial-gradient(circle at center, #2b0a16 0%, #0d0206 100%);
      font-family: 'Montserrat', sans-serif;
      color: #fff;
    }
    canvas {
      display: block;
    }
    .overlay {
      position: absolute;
      top: 7%;
      width: 100%;
      text-align: center;
      pointer-events: none;
      z-index: 10;
      padding: 0 20px;
    }
    .subtitle {
      font-size: 1.1rem;
      letter-spacing: 5px;
      text-transform: uppercase;
      color: #ffb3c6;
      margin-bottom: 8px;
      opacity: 0;
      animation: fadeDown 1.5s ease forwards 0.4s;
    }
    .her-name {
      font-family: 'Great Vibes', cursive;
      font-size: 4.5rem;
      color: #fff0f3;
      text-shadow: 0 0 20px rgba(255, 77, 109, 0.8), 0 0 40px rgba(255, 77, 109, 0.4);
      opacity: 0;
      animation: fadeUp 1.8s ease forwards 0.8s;
    }
    .hint {
      position: absolute;
      bottom: 25px;
      width: 100%;
      text-align: center;
      font-size: 0.85rem;
      color: rgba(255, 194, 209, 0.6);
      letter-spacing: 1px;
      pointer-events: none;
    }
    @keyframes fadeDown {
      from { opacity: 0; transform: translateY(-15px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(15px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @media (max-width: 600px) {
      .meow { font-size: 3.3rem; }
      .subtitle { font-size: 0.9rem; }
    }
  </style>
</head>
<body>

  <!-- EDIT TEXT HERE -->
  <div class="overlay">
    <div class="subtitle">For You</div>
    <div class="her-name" id="nameDisplay">Her Name</div>
  </div>

  <div class="hint">Drag to rotate • Scroll or pinch to zoom</div>

  <!-- Three.js & OrbitControls from Free CDN -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>

  <script>
    // 1. OPTIONAL: Allow passing name via URL like ?name=Ananya
    const urlParams = new URLSearchParams(window.location.search);
    const customName = urlParams.get('name');
    if (customName) {
      document.getElementById('nameDisplay').textContent = customName;
    }

    // 2. Scene, Camera & Renderer Setup
    const scene = new THREE.Scene();
    scene.fog = new THREE.FogExp2(0x140309, 0.035);

    const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 100);
    camera.position.set(0, 4.5, 11);

    const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    document.body.appendChild(renderer.domElement);

    // 3. Mouse/Touch Controls
    const controls = new THREE.OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.05;
    controls.target.set(0, 1.2, 0);
    controls.minDistance = 5;
    controls.maxDistance = 18;

    // 4. Lighting
    const ambientLight = new THREE.AmbientLight(0xffccd5, 0.6);
    scene.add(ambientLight);

    const mainLight = new THREE.DirectionalLight(0xffffff, 1.3);
    mainLight.position.set(5, 10, 7);
    scene.add(mainLight);

    const rimLight = new THREE.PointLight(0xff4d6d, 1.8, 20);
    rimLight.position.set(-4, 4, -5);
    scene.add(rimLight);

    // 5. Materials
    const petalMaterials = [
      new THREE.MeshStandardMaterial({ color: 0xd90429, roughness: 0.35, metalness: 0.1, side: THREE.DoubleSide }),
      new THREE.MeshStandardMaterial({ color: 0xef233c, roughness: 0.4, metalness: 0.05, side: THREE.DoubleSide }),
      new THREE.MeshStandardMaterial({ color: 0x9b001d, roughness: 0.3, metalness: 0.1, side: THREE.DoubleSide })
    ];
    const stemMat = new THREE.MeshStandardMaterial({ color: 0x1b4332, roughness: 0.6 });
    const wrapMat = new THREE.MeshStandardMaterial({
      color: 0xf8edeb,
      roughness: 0.75,
      side: THREE.DoubleSide
    });
    const ribbonMat = new THREE.MeshStandardMaterial({ color: 0xff4d6d, roughness: 0.3 });

    // 6. Bouquet Group
    const bouquet = new THREE.Group();
    scene.add(bouquet);

    // Create a single cupped 3D petal geometry
    function createPetalGeometry() {
      const geo = new THREE.SphereGeometry(0.42, 16, 16, 0, Math.PI * 0.85, 0, Math.PI * 0.7);
      geo.scale(1, 1.35, 0.75);
      return geo;
    }
    const petalGeo = createPetalGeometry();

    // Build a procedural 3D Rose
    function createRose(scale = 1) {
      const roseGroup = new THREE.Group();

      // Inner bud core
      const coreGeo = new THREE.ConeGeometry(0.18, 0.45, 12);
      const core = new THREE.Mesh(coreGeo, petalMaterials[2]);
      core.position.y = 0.15;
      roseGroup.add(core);

      // Spiral layers of petals (golden angle ~ 137.5 deg)
      const totalPetals = 26;
      const goldenAngle = 2.39996;

      for (let i = 0; i < totalPetals; i++) {
        const progress = i / totalPetals;
        const mat = petalMaterials[i % petalMaterials.length];
        const petal = new THREE.Mesh(petalGeo, mat);

        const angle = i * goldenAngle;
        const radius = 0.08 + progress * 0.36;
        const tilt = 0.2 + progress * 0.95;

        petal.position.set(
          Math.cos(angle) * radius,
          progress * 0.08,
          Math.sin(angle) * radius
        );

        petal.rotation.y = -angle + Math.PI / 2;
        petal.rotation.x = tilt;
        const petalScale = 0.45 + progress * 0.75;
        petal.scale.set(petalScale, petalScale, petalScale);

        roseGroup.add(petal);
      }

      // Green calyx base under the petals
      const calyxGeo = new THREE.ConeGeometry(0.25, 0.35, 8);
      const calyx = new THREE.Mesh(calyxGeo, stemMat);
      calyx.rotation.x = Math.PI;
      calyx.position.y = -0.18;
      roseGroup.add(calyx);

      roseGroup.scale.set(scale, scale, scale);
      return roseGroup;
    }

    // 7. Arrange Roses in a Dome Bouquet
    const rosePositions = [
      { x: 0, y: 2.3, z: 0, rx: 0, rz: 0, s: 1.15 },        // Center hero rose
      { x: 0.95, y: 2.05, z: 0.4, rx: 0.2, rz: -0.35, s: 1.0 },
      { x: -0.95, y: 2.05, z: 0.4, rx: 0.2, rz: 0.35, s: 1.0 },
      { x: 0.55, y: 2.0, z: -0.85, rx: -0.35, rz: -0.2, s: 1.0 },
      { x: -0.55, y: 2.0, z: -0.85, rx: -0.35, rz: 0.2, s: 1.0 },
      { x: 0, y: 1.95, z: 1.05, rx: 0.45, rz: 0, s: 0.98 },
      { x: 1.55, y: 1.55, z: -0.2, rx: -0.1, rz: -0.6, s: 0.92 },
      { x: -1.55, y: 1.55, z: -0.2, rx: -0.1, rz: 0.6, s: 0.92 },
      { x: 1.2, y: 1.55, z: 1.1, rx: 0.45, rz: -0.45, s: 0.92 },
      { x: -1.2, y: 1.55, z: 1.1, rx: 0.45, rz: 0.45, s: 0.92 },
      { x: 0, y: 1.5, z: -1.55, rx: -0.65, rz: 0, s: 0.92 },
      { x: 1.1, y: 1.5, z: -1.2, rx: -0.45, rz: -0.45, s: 0.9 }
    ];

    rosePositions.forEach(pos => {
      const rose = createRose(pos.s);
      rose.position.set(pos.x, pos.y, pos.z);
      rose.rotation.set(pos.rx, Math.random() * Math.PI, pos.rz);
      bouquet.add(rose);

      // Add green stem connecting rose head down to the grip
      const start = new THREE.Vector3(pos.x, pos.y - 0.1, pos.z);
      const end = new THREE.Vector3(pos.x * 0.12, -2.4, pos.z * 0.12);
      const curve = new THREE.LineCurve3(start, end);
      const stemGeo = new THREE.TubeGeometry(curve, 6, 0.045, 8, false);
      const stem = new THREE.Mesh(stemGeo, stemMat);
      bouquet.add(stem);
    });

    // 8. Bouquet Wrapping Cone & Ribbon
    const coneGeo = new THREE.CylinderGeometry(2.15, 0.35, 3.6, 32, 1, true);
    const cone = new THREE.Mesh(coneGeo, wrapMat);
    cone.position.y = 0.1;
    bouquet.add(cone);

    // Pink satin ribbon tie around the waist
    const ribbonGeo = new THREE.TorusGeometry(0.56, 0.08, 12, 32);
    const ribbon = new THREE.Mesh(ribbonGeo, ribbonMat);
    ribbon.rotation.x = Math.PI / 2;
    ribbon.position.y = -1.1;
    bouquet.add(ribbon);

    // 9. Floating Glowing Petals / Dust Particles
    const particleCount = 120;
    const particleGeo = new THREE.BufferGeometry();
    const positions = new Float32Array(particleCount * 3);

    for (let i = 0; i < particleCount * 3; i += 3) {
      positions[i] = (Math.random() - 0.5) * 14;
      positions[i + 1] = (Math.random() - 0.5) * 10;
      positions[i + 2] = (Math.random() - 0.5) * 14;
    }
    particleGeo.setAttribute('position', new THREE.BufferAttribute(positions, 3));

    const particleMat = new THREE.PointsMaterial({
      color: 0xff758f,
      size: 0.1,
      transparent: true,
      opacity: 0.8
    });
    const particles = new THREE.Points(particleGeo, particleMat);
    scene.add(particles);

    // 10. Animation Loop
    const clock = new THREE.Clock();
    function animate() {
      requestAnimationFrame(animate);
      const elapsed = clock.getElapsedTime();

      // Gentle breathing and slow rotation
      bouquet.rotation.y = Math.sin(elapsed * 0.4) * 0.5 + elapsed * 0.15;
      bouquet.position.y = Math.sin(elapsed * 1.5) * 0.12 - 0.3;

      particles.rotation.y = elapsed * 0.05;
      particles.position.y = Math.sin(elapsed * 0.8) * 0.2;

      controls.update();
      renderer.render(scene, camera);
    }
    animate();

    // 11. Handle Window Resize
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
