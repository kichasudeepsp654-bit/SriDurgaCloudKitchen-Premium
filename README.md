<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>3D Virtual Showroom Store</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }

    body {
      font-family: 'Inter', sans-serif;
      overflow: hidden;
      background: #e5e2dc;
      color: #111;
    }

    #canvas-container {
      width: 100vw;
      height: 100vh;
      display: block;
      cursor: grab;
    }

    #canvas-container:active {
      cursor: grabbing;
    }

    /* Top Brand Header */
    .top-header {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%);
      text-align: center;
      z-index: 10;
      pointer-events: none;
    }

    .brand-logo {
      font-size: 22px;
      font-weight: 800;
      letter-spacing: 2px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .brand-sub {
      font-size: 9px;
      letter-spacing: 4px;
      color: #666;
      margin-top: 2px;
      text-transform: uppercase;
    }

    /* Product Hover Label */
    .hover-label {
      position: fixed;
      bottom: 115px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 13px;
      font-weight: 500;
      color: #333;
      background: rgba(255, 255, 255, 0.75);
      backdrop-filter: blur(8px);
      padding: 6px 16px;
      border-radius: 20px;
      opacity: 0;
      transition: opacity 0.25s ease;
      pointer-events: none;
      z-index: 10;
    }

    .hover-label.visible {
      opacity: 1;
    }

    /* Bottom Floating Dock */
    .bottom-dock {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(255, 255, 255, 0.85);
      backdrop-filter: blur(14px);
      padding: 6px;
      border-radius: 999px;
      display: flex;
      align-items: center;
      gap: 4px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.6);
      z-index: 20;
    }

    .nav-btn {
      border: none;
      background: transparent;
      padding: 9px 18px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 500;
      color: #444;
      cursor: pointer;
      transition: all 0.25s ease;
    }

    .nav-btn:hover {
      color: #000;
      background: rgba(0, 0, 0, 0.05);
    }

    .nav-btn.active {
      background: #111;
      color: #fff;
      font-weight: 600;
    }

    .info-btn {
      width: 32px;
      height: 32px;
      border-radius: 50%;
      border: 1px solid #ddd;
      background: #fff;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      margin-left: 4px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Cart Badge */
    .cart-pill {
      position: fixed;
      top: 24px;
      right: 28px;
      background: #111;
      color: #fff;
      padding: 10px 18px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      z-index: 20;
      box-shadow: 0 6px 20px rgba(0,0,0,0.12);
    }

    /* Product Detail Side Card (Matches Video End Screen) */
    .product-modal {
      position: fixed;
      top: 50%;
      right: -420px;
      transform: translateY(-50%);
      width: 350px;
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(16px);
      border-radius: 20px;
      padding: 28px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.14);
      transition: right 0.4s cubic-bezier(0.16, 1, 0.3, 1);
      z-index: 30;
    }

    .product-modal.open {
      right: 36px;
    }

    .close-modal {
      position: absolute;
      top: 18px;
      right: 18px;
      background: #f2f2f2;
      border: none;
      width: 30px;
      height: 30px;
      border-radius: 50%;
      font-size: 16px;
      cursor: pointer;
    }

    .modal-cat {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: #888;
      margin-bottom: 6px;
    }

    .modal-title {
      font-size: 20px;
      font-weight: 700;
      line-height: 1.3;
      margin-bottom: 10px;
    }

    .modal-price {
      font-size: 18px;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .modal-color {
      font-size: 12px;
      color: #666;
      margin-bottom: 20px;
    }

    .size-header {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      color: #666;
      margin-bottom: 10px;
    }

    .size-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 22px;
    }

    .size-box {
      padding: 10px 0;
      border: 1px solid #ddd;
      border-radius: 8px;
      text-align: center;
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      background: #fff;
      transition: all 0.2s;
    }

    .size-box:hover {
      border-color: #111;
    }

    .size-box.selected {
      background: #111;
      color: #fff;
      border-color: #111;
      font-weight: 600;
    }

    .add-cart-btn {
      width: 100%;
      padding: 14px;
      border: none;
      border-radius: 999px;
      background: #111;
      color: #fff;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.3s ease;
    }

    .add-cart-btn.added {
      background: #2e9e5b;
    }

    .hint-text {
      position: fixed;
      bottom: 82px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 11px;
      color: #777;
      pointer-events: none;
    }
  </style>
</head>
<body>

  <!-- Top Branding -->
  <div class="top-header">
    <div class="brand-logo">BRAND STUDIO ✓</div>
    <div class="brand-sub">Virtual Store</div>
  </div>

  <!-- Cart Counter -->
  <div class="cart-pill" id="cart-btn">Cart (<span id="cart-count">0</span>)</div>

  <!-- 3D Viewport -->
  <div id="canvas-container"></div>

  <!-- Hover Product Name -->
  <div class="hover-label" id="hover-label"></div>
  <div class="hint-text" id="hint-text">Drag to look around • Click any item or use menu below</div>

  <!-- Bottom Floating Navigation -->
  <div class="bottom-dock">
    <button class="nav-btn active" data-view="store">Store</button>
    <button class="nav-btn" data-view="clothing">Clothing</button>
    <button class="nav-btn" data-view="caps">Caps</button>
    <button class="nav-btn" data-view="bags">Bags</button>
    <button class="nav-btn" data-view="shoes">Shoes</button>
    <button class="info-btn" title="Drag mouse to rotate room, scroll or drag items in Clothing view">i</button>
  </div>

  <!-- Product Detail Modal -->
  <div class="product-modal" id="product-modal">
    <button class="close-modal" id="close-modal">×</button>
    <div class="modal-cat" id="m-cat">Clothing</div>
    <div class="modal-title" id="m-title">Tech Fleece Windrunner Jacket</div>
    <div class="modal-price" id="m-price">₹8,295</div>
    <div class="modal-color" id="m-color">Tough Red / Black</div>

    <div class="size-header">
      <span>Select size</span>
      <span>Men's</span>
    </div>
    <div class="size-grid" id="size-grid">
      <div class="size-box">XS</div>
      <div class="size-box">S</div>
      <div class="size-box">M</div>
      <div class="size-box">L</div>
      <div class="size-box selected">XL</div>
      <div class="size-box">XXL</div>
    </div>

    <button class="add-cart-btn" id="add-cart-btn">Add to Cart</button>
  </div>

  <!-- Three.js & OrbitControls via CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
        "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
      }
    }
  </script>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    // 1. SCENE, CAMERA & RENDERER SETUP
    const container = document.getElementById('canvas-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0xeae6df);
    scene.fog = new THREE.Fog(0xeae6df, 18, 45);

    const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 100);
    camera.position.set(0, 2.2, 8.5);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.dampingFactor = 0.06;
    controls.maxPolarAngle = Math.PI / 2 - 0.05;
    controls.minPolarAngle = Math.PI / 4;
    controls.minDistance = 3;
    controls.maxDistance = 12;
    controls.target.set(0, 2.0, 0);

    // 2. SHOWROOM LIGHTING
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.85);
    scene.add(ambientLight);

    const dirLight = new THREE.DirectionalLight(0xfffdf8, 0.9);
    dirLight.position.set(4, 10, 6);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.width = 2048;
    dirLight.shadow.mapSize.height = 2048;
    scene.add(dirLight);

    const fillLight = new THREE.DirectionalLight(0xeef4ff, 0.4);
    fillLight.position.set(-6, 5, -4);
    scene.add(fillLight);

    // 3. SHOWROOM ARCHITECTURE (Walls & Floor)
    const floorMat = new THREE.MeshStandardMaterial({ color: 0xd8d2c7, roughness: 0.75 });
    const floor = new THREE.Mesh(new THREE.PlaneGeometry(30, 30), floorMat);
    floor.rotation.x = -Math.PI / 2;
    floor.receiveShadow = true;
    scene.add(floor);

    const wallMat = new THREE.MeshStandardMaterial({ color: 0xf4f2ed, roughness: 0.9 });
    
    // Back Wall (Clothing)
    const backWall = new THREE.Mesh(new THREE.BoxGeometry(22, 9, 0.4), wallMat);
    backWall.position.set(0, 4.5, -6);
    backWall.receiveShadow = true;
    scene.add(backWall);

    // Right Wall (Shoes)
    const rightWall = new THREE.Mesh(new THREE.BoxGeometry(0.4, 9, 22), wallMat);
    rightWall.position.set(11, 4.5, 0);
    rightWall.receiveShadow = true;
    scene.add(rightWall);

    // Left Wall (Caps)
    const leftWall = new THREE.Mesh(new THREE.BoxGeometry(0.4, 9, 22), wallMat);
    leftWall.position.set(-11, 4.5, 0);
    leftWall.receiveShadow = true;
    scene.add(leftWall);

    // Front Wall (Bags)
    const frontWall = new THREE.Mesh(new THREE.BoxGeometry(22, 9, 0.4), wallMat);
    frontWall.position.set(0, 4.5, 11);
    frontWall.receiveShadow = true;
    scene.add(frontWall);

    // Helper: Create Wall Signage Texture
    function createSignTexture(title, subtitle = '') {
      const canvas = document.createElement('canvas');
      canvas.width = 1024;
      canvas.height = 256;
      const ctx = canvas.getContext('2d');
      ctx.fillStyle = '#111111';
      ctx.font = '900 110px Inter, Arial, sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText(title, 512, 145);
      if (subtitle) {
        ctx.font = '500 32px Inter, Arial, sans-serif';
        ctx.fillStyle = '#666666';
        ctx.fillText(subtitle, 512, 200);
      }
      const tex = new THREE.CanvasTexture(canvas);
      return tex;
    }

    const mainSign = new THREE.Mesh(
      new THREE.PlaneGeometry(5, 1.25),
      new THREE.MeshBasicMaterial({ map: createSignTexture('SHOWROOM'), transparent: true })
    );
    mainSign.position.set(0, 4.6, -5.78);
    scene.add(mainSign);

    // 4. INTERACTIVE PRODUCTS DATA & BUILDERS
    const interactableObjects = [];
    const clothingGroup = new THREE.Group();
    scene.add(clothingGroup);

    // Clothing Rack Bar
    const rackBar = new THREE.Mesh(
      new THREE.CylinderGeometry(0.035, 0.035, 10.5, 16),
      new THREE.MeshStandardMaterial({ color: 0x222222, metalness: 0.8, roughness: 0.2 })
    );
    rackBar.rotation.z = Math.PI / 2;
    rackBar.position.set(0, 3.35, -5.2);
    scene.add(rackBar);

    const jackets = [
      { name: 'Tech Fleece Windrunner Jacket', price: '₹8,295', colorName: 'Tough Red / Black', color: 0xd92626, accent: 0x1a1a1a },
      { name: 'Dri-FIT ADV Running Top', price: '₹4,495', colorName: 'Volt Neon Green', color: 0x5ce619, accent: 0x4bc412 },
      { name: 'Solo Fleece Crew-Neck', price: '₹5,695', colorName: 'Deep Royal Blue', color: 0x1d3fa3, accent: 0x163182 },
      { name: 'ACG Lava Flow Down Jacket', price: '₹12,995', colorName: 'Safety Orange', color: 0xff5500, accent: 0xe04800 },
      { name: 'Club Pullover Fleece Hoodie', price: '₹4,995', colorName: 'Glacier Ice Blue', color: 0xb5d3e7, accent: 0x9ec0d6 },
      { name: 'Club Corduroy Coaches Jacket', price: '₹7,495', colorName: 'Cacao Wow Brown', color: 0x8c5230, accent: 0x734124 },
      { name: 'Windrunner Lined Jacket', price: '₹6,895', colorName: 'Black / Cyber Volt', color: 0x222222, accent: 0xc8f524 },
      { name: 'Sportswear 1/2-Zip Fleece', price: '₹5,995', colorName: 'Fir Forest Green', color: 0x3b6e4c, accent: 0x2d573b }
    ];

    jackets.forEach((item, idx) => {
      const garment = new THREE.Group();
      const spacing = 1.15;
      const startX = -((jackets.length - 1) * spacing) / 2;
      garment.position.set(startX + idx * spacing, 2.35, -5.2);

      // Hanger Hook
      const hook = new THREE.Mesh(
        new THREE.TorusGeometry(0.08, 0.015, 8, 16, Math.PI),
        new THREE.MeshStandardMaterial({ color: 0x444444, metalness: 0.7 })
      );
      hook.position.y = 0.96;
      garment.add(hook);

      // Torso
      const torsoMat = new THREE.MeshStandardMaterial({ color: item.color, roughness: 0.75 });
      const torso = new THREE.Mesh(new THREE.BoxGeometry(0.76, 1.15, 0.24), torsoMat);
      torso.position.y = 0.25;
      torso.castShadow = true;
      garment.add(torso);

      // Lower Color-Block Accent
      const lower = new THREE.Mesh(
        new THREE.BoxGeometry(0.77, 0.45, 0.25),
        new THREE.MeshStandardMaterial({ color: item.accent, roughness: 0.8 })
      );
      lower.position.y = -0.1;
      garment.add(lower);

      // Hood / Collar
      const hood = new THREE.Mesh(new THREE.SphereGeometry(0.24, 16, 12), torsoMat);
      hood.position.set(0, 0.85, -0.04);
      garment.add(hood);

      // Left & Right Sleeves
      const sleeveGeo = new THREE.BoxGeometry(0.2, 1.0, 0.2);
      const leftSleeve = new THREE.Mesh(sleeveGeo, torsoMat);
      leftSleeve.position.set(-0.46, 0.26, 0);
      leftSleeve.rotation.z = 0.08;
      leftSleeve.castShadow = true;
      garment.add(leftSleeve);

      const rightSleeve = new THREE.Mesh(sleeveGeo, torsoMat);
      rightSleeve.position.set(0.46, 0.26, 0);
      rightSleeve.rotation.z = -0.08;
      rightSleeve.castShadow = true;
      garment.add(rightSleeve);

      // Attach Product Metadata to all child meshes for Raycasting
      garment.traverse((child) => {
        if (child.isMesh) {
          child.userData = {
            category: 'Clothing',
            name: item.name,
            price: item.price,
            colorName: item.colorName,
            parentGroup: garment,
            baseZ: -5.2
          };
          interactableObjects.push(child);
        }
      });

      clothingGroup.add(garment);
    });

    // --- SHOES SECTION (Right Wall - Wooden Display Niche) ---
    const shoeWoodPanel = new THREE.Mesh(
      new THREE.BoxGeometry(0.3, 4.2, 7.5),
      new THREE.MeshStandardMaterial({ color: 0xc49456, roughness: 0.65 })
    );
    shoeWoodPanel.position.set(10.7, 2.5, 0);
    scene.add(shoeWoodPanel);

    const shoeColors = [0xffffff, 0xbfa382, 0x999999, 0x2255dd, 0xd4ff00, 0x556677];
    const shoeNames = ['Air Max Pulse', 'Dunk Low Retro', 'Zoom Vomero 5', 'Air Force 1 Low', 'Pegasus 41 Volt', 'Metcon 9'];
    let sIdx = 0;
    for (let row = 0; row < 2; row++) {
      const shelf = new THREE.Mesh(
        new THREE.BoxGeometry(0.6, 0.08, 6.8),
        new THREE.MeshStandardMaterial({ color: 0xfafafa })
      );
      shelf.position.set(10.45, 1.6 + row * 1.4, 0);
      scene.add(shelf);

      for (let col = 0; col < 3; col++) {
        const shoeGroup = new THREE.Group();
        shoeGroup.position.set(10.4, 1.82 + row * 1.4, -2.1 + col * 2.1);

        const sole = new THREE.Mesh(
          new THREE.BoxGeometry(0.32, 0.12, 0.72),
          new THREE.MeshStandardMaterial({ color: 0xffffff })
        );
        const upper = new THREE.Mesh(
          new THREE.BoxGeometry(0.28, 0.22, 0.55),
          new THREE.MeshStandardMaterial({ color: shoeColors[sIdx] })
        );
        upper.position.set(0, 0.15, -0.05);
        shoeGroup.add(sole, upper);

        const sName = shoeNames[sIdx];
        shoeGroup.traverse((c) => {
          if (c.isMesh) {
            c.userData = {
              category: 'Shoes',
              name: sName,
              price: '₹10,795',
              colorName: 'Limited Edition',
              parentGroup: shoeGroup
            };
            interactableObjects.push(c);
          }
        });
        scene.add(shoeGroup);
        sIdx++;
      }
    }

    // --- CAPS SECTION (Left Wall - Pegboard Display) ---
    const capBoard = new THREE.Mesh(
      new THREE.BoxGeometry(0.25, 3.2, 6.2),
      new THREE.MeshStandardMaterial({ color: 0xd1a46b, roughness: 0.7 })
    );
    capBoard.position.set(-10.75, 2.7, 0);
    scene.add(capBoard);

    const capColors = [0x1c3d8f, 0xd62828, 0xf4f4f4, 0x8d5524, 0xe76f51, 0x2a9d8f];
    capColors.forEach((col, i) => {
      const row = Math.floor(i / 3);
      const c = i % 3;
      const cap = new THREE.Mesh(
        new THREE.SphereGeometry(0.32, 16, 12, 0, Math.PI * 2, 0, Math.PI / 2),
        new THREE.MeshStandardMaterial({ color: col })
      );
      cap.position.set(-10.5, 2.0 + row * 1.2, -1.8 + c * 1.8);
      cap.rotation.z = -Math.PI / 2;
      cap.userData = {
        category: 'Caps',
        name: `Club Unstructured Cap #${i + 1}`,
        price: '₹1,495',
        colorName: 'Organic Cotton Twill',
        parentGroup: cap
      };
      interactableObjects.push(cap);
      scene.add(cap);
    });

    // --- BAGS SECTION (Front Wall - Cubby Shelf) ---
    const bagShelf = new THREE.Mesh(
      new THREE.BoxGeometry(6.5, 3.0, 0.8),
      new THREE.MeshStandardMaterial({ color: 0xc89a63 })
    );
    bagShelf.position.set(0, 1.6, 10.4);
    scene.add(bagShelf);

    const bagColors = [0x1e40af, 0xff5a5f, 0xa3e635, 0xdc2626, 0xf3f4f6];
    bagColors.forEach((col, i) => {
      const bag = new THREE.Mesh(
        new THREE.BoxGeometry(0.75, 0.9, 0.45),
        new THREE.MeshStandardMaterial({ color: col })
      );
      bag.position.set(-2.2 + i * 1.1, 3.55, 10.4);
      bag.userData = {
        category: 'Bags',
        name: `Heritage Utility Backpack #${i + 1}`,
        price: '₹3,295',
        colorName: 'Water-Resistant Nylon',
        parentGroup: bag
      };
      interactableObjects.push(bag);
      scene.add(bag);
    });

    // 5. CAMERA PRESET TRANSITIONS (Bottom Dock Navigation)
    const views = {
      store:    { pos: new THREE.Vector3(0, 2.2, 8.5),   target: new THREE.Vector3(0, 2.0, 0) },
      clothing: { pos: new THREE.Vector3(0, 2.5, -1.1),  target: new THREE.Vector3(0, 2.45, -5.2) },
      shoes:    { pos: new THREE.Vector3(4.2, 2.4, 0),   target: new THREE.Vector3(10.5, 2.3, 0) },
      caps:     { pos: new THREE.Vector3(-4.2, 2.6, 0),  target: new THREE.Vector3(-10.5, 2.6, 0) },
      bags:     { pos: new THREE.Vector3(0, 2.8, 4.0),   target: new THREE.Vector3(0, 2.5, 10.4) }
    };

    let activeView = 'store';
    let isTransitioning = false;
    let targetCamPos = views.store.pos.clone();
    let targetLookAt = views.store.target.clone();

    document.querySelectorAll('.nav-btn').forEach((btn) => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        activeView = btn.dataset.view;
        targetCamPos.copy(views[activeView].pos);
        targetLookAt.copy(views[activeView].target);
        isTransitioning = true;
        closeModal();

        document.getElementById('hint-text').textContent =
          activeView === 'clothing'
            ? 'Scroll or drag sideways to browse rack • Click jacket for details'
            : 'Drag to look around • Click any item or use menu below';
      });
    });

    // Horizontal Rack Scrolling when in Clothing View
    let rackOffsetX = 0;
    window.addEventListener('wheel', (e) => {
      if (activeView === 'clothing') {
        rackOffsetX -= e.deltaY * 0.005;
        rackOffsetX = THREE.MathUtils.clamp(rackOffsetX, -3.5, 3.5);
      }
    });

    // 6. RAYCASTING (Hover & Click Interaction)
    const raycaster = new THREE.Raycaster();
    const mouse = new THREE.Vector2();
    const hoverLabel = document.getElementById('hover-label');
    let hoveredGroup = null;
    let pointerDownPos = { x: 0, y: 0 };

    window.addEventListener('pointermove', (e) => {
      mouse.x = (e.clientX / window.innerWidth) * 2 - 1;
      mouse.y = -(e.clientY / window.innerHeight) * 2 + 1;

      raycaster.setFromCamera(mouse, camera);
      const intersects = raycaster.intersectObjects(interactableObjects);

      if (intersects.length > 0) {
        const hit = intersects[0].object;
        const data = hit.userData;
        hoveredGroup = data.parentGroup;
        hoverLabel.textContent = `${data.name} — ${data.price}`;
        hoverLabel.classList.add('visible');
        document.body.style.cursor = 'pointer';
      } else {
        hoveredGroup = null;
        hoverLabel.classList.remove('visible');
        document.body.style.cursor = 'grab';
      }
    });

    window.addEventListener('pointerdown', (e) => {
      pointerDownPos = { x: e.clientX, y: e.clientY };
      isTransitioning = false; // Stop auto-camera if user grabs manually
    });

    window.addEventListener('pointerup', (e) => {
      const moveDist = Math.hypot(e.clientX - pointerDownPos.x, e.clientY - pointerDownPos.y);
      if (moveDist > 6) return; // Ignore drags, only register clean clicks

      raycaster.setFromCamera(mouse, camera);
      const intersects = raycaster.intersectObjects(interactableObjects);
      if (intersects.length > 0) {
        openProductModal(intersects[0].object.userData);
      }
    });

    // 7. MODAL & CART LOGIC
    const modal = document.getElementById('product-modal');
    const addCartBtn = document.getElementById('add-cart-btn');
    let cartCount = 0;

    function openProductModal(data) {
      document.getElementById('m-cat').textContent = data.category;
      document.getElementById('m-title').textContent = data.name;
      document.getElementById('m-price').textContent = data.price;
      document.getElementById('m-color').textContent = data.colorName;

      addCartBtn.textContent = 'Add to Cart';
      addCartBtn.classList.remove('added');
      modal.classList.add('open');
    }

    function closeModal() {
      modal.classList.remove('open');
    }

    document.getElementById('close-modal').addEventListener('click', closeModal);

    // Size Selection
    document.querySelectorAll('.size-box').forEach((box) => {
      box.addEventListener('click', () => {
        document.querySelectorAll('.size-box').forEach(b => b.classList.remove('selected'));
        box.classList.add('selected');
        addCartBtn.textContent = 'Add to Cart';
        addCartBtn.classList.remove('added');
      });
    });

    // Add to Cart Button
    addCartBtn.addEventListener('click', () => {
      if (!addCartBtn.classList.contains('added')) {
        cartCount++;
        document.getElementById('cart-count').textContent = cartCount;
        addCartBtn.textContent = 'Added to cart ✓';
        addCartBtn.classList.add('added');
      }
    });

    // 8. ANIMATION LOOP
    function animate() {
      requestAnimationFrame(animate);

      // Smooth Camera Navigation
      if (isTransitioning) {
        camera.position.lerp(targetCamPos, 0.07);
        controls.target.lerp(targetLookAt, 0.07);
        if (camera.position.distanceTo(targetCamPos) < 0.05) {
          isTransitioning = false;
        }
      }

      // Smooth Rack Slide
      clothingGroup.position.x = THREE.MathUtils.lerp(clothingGroup.position.x, rackOffsetX, 0.1);

      // Subtle Hover Pop-out Effect on Garments
      clothingGroup.children.forEach((garment) => {
        const targetZ = garment === hoveredGroup ? -4.75 : -5.2;
        const targetScale = garment === hoveredGroup ? 1.07 : 1.0;
        garment.position.z = THREE.MathUtils.lerp(garment.position.z, targetZ, 0.12);
        garment.scale.lerp(new THREE.Vector3(targetScale, targetScale, targetScale), 0.12);
      });

      controls.update();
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

