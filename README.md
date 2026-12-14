# planet
planet
<!doctype html>
<html lang="no">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Min egen planet</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      color: white;
      background: #080b18;
      font: 16px system-ui, sans-serif;
    }

    #info {
      position: fixed;
      top: 22px;
      left: 24px;
      z-index: 1;
      max-width: 300px;
      padding: 16px 20px;
      border: 1px solid #ffffff30;
      border-radius: 14px;
      background: #10172acc;
      backdrop-filter: blur(8px);
    }

    h1 { margin: 0 0 6px; font-size: 1.35rem; }
    p { margin: 0; color: #c5cde0; }
    canvas { display: block; }
  </style>
</head>
<body>
  <div id="info">
    <h1>Min egen planet</h1>
    <p>Dra med musen for å rotere planeten. Bruk rullehjulet for å zoome.</p>
  </div>

  <script type="module">
    import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js";
    import { OrbitControls } from "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/controls/OrbitControls.js";

    const scene = new THREE.Scene();
    scene.background = new THREE.Color("#080b18");

    const camera = new THREE.PerspectiveCamera(
      45, window.innerWidth / window.innerHeight, 0.1, 100
    );
    camera.position.set(0, 0, 4);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    document.body.appendChild(renderer.domElement);

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.minDistance = 2;
    controls.maxDistance = 8;

    // Planetens farger og overflate
    const planet = new THREE.Mesh(
      new THREE.SphereGeometry(1, 96, 96),
      new THREE.MeshStandardMaterial({
        color: "#3987c9",
        roughness: 0.85,
        metalness: 0.05
      })
    );
    scene.add(planet);

    // Grønne «landområder» som små flater på planeten
    const landMaterial = new THREE.MeshStandardMaterial({
      color: "#73b86b",
      roughness: 1
    });

    const landShapes = [
      [0.25, 0.35, 0.28],
      [-0.45, 0.05, 0.2],
      [0.48, -0.35, 0.24],
      [-0.1, -0.5, 0.16]
    ];

    for (const [x, y, size] of landShapes) {
      const z = Math.sqrt(Math.max(0, 1 - x * x - y * y));
      const patch = new THREE.Mesh(
        new THREE.CircleGeometry(size, 32),
        landMaterial
      );
      patch.position.set(x, y, z);
      patch.lookAt(x * 2, y * 2, z * 2);
      patch.scale.set(1, 0.7, 1);
      planet.add(patch);
    }

    // Lys og tähtetäusta
    scene.add(new THREE.AmbientLight(0xffffff, 1.1));

    const sun = new THREE.DirectionalLight(0xffffff, 3);
    sun.position.set(4, 3, 5);
    scene.add(sun);

    const starGeometry = new THREE.BufferGeometry();
    const starPositions = [];

    for (let i = 0; i < 900; i++) {
      starPositions.push(
        (Math.random() - 0.5) * 30,
        (Math.random() - 0.5) * 30,
        (Math.random() - 0.5) * 30
      );
    }

    starGeometry.setAttribute(
      "position",
      new THREE.Float32BufferAttribute(starPositions, 3)
    );

    scene.add(new THREE.Points(
      starGeometry,
      new THREE.PointsMaterial({ color: "white", size: 0.035 })
    ));

    function animate() {
      requestAnimationFrame(animate);
      planet.rotation.y += 0.0015;
      controls.update();
      renderer.render(scene, camera);
    }

    animate();

    window.addEventListener("resize", () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>
