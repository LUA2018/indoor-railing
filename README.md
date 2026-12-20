# indoor-railing

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Virtual Indoor Railing Designer</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, -apple-system, sans-serif; margin: 0; background: #f5f5f5; color: #333; }
    .container { max-width: 1400px; margin: 0 auto; padding: 20px; }
    h1 { text-align: center; color: #2c3e50; }
    .layout { display: grid; grid-template-columns: 320px 1fr; gap: 20px; }
    @media (max-width: 900px) { .layout { grid-template-columns: 1fr; } }
    .controls, .output { background: white; padding: 20px; border-radius: 12px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
    .controls label, .controls select, .controls input { display: block; width: 100%; margin: 8px 0; }
    .controls button { background: #3498db; color: white; border: none; padding: 12px; border-radius: 6px; cursor: pointer; width: 100%; font-size: 16px; margin-top: 10px; }
    .controls button:hover { background: #2980b9; }
    #canvas-container { height: 500px; background: #e0e0e0; border-radius: 8px; overflow: hidden; }
    #parts-list { margin-top: 20px; }
    table { width: 100%; border-collapse: collapse; margin: 10px 0; }
    th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
    th { background: #f8f9fa; }
    .search-btns { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 6px; }
    .search-btns button, .custom-search button { background: #27ae60; color: white; border: none; padding: 6px 10px; border-radius: 4px; cursor: pointer; font-size: 13px; }
    .search-btns button:hover, .custom-search button:hover { background: #219653; }
    .custom-search { margin-top: 15px; display: flex; gap: 8px; }
    .custom-search input { flex: 1; padding: 8px; }
    .note { font-size: 0.85em; color: #666; margin-top: 15px; padding: 10px; background: #fff3cd; border-radius: 6px; }
  </style>
</head>
<body>
  <div class="container">
    <h1>Virtual Indoor Railing Designer</h1>
    <div class="layout">
      <div class="controls">
        <label>Length (ft): <input type="number" id="length" value="10" min="3" max="40" step="0.5"></label>
        <label>Height (inches): <input type="number" id="height" value="36" min="30" max="48" step="1"></label>
        <label>Style:
          <select id="style">
            <option value="wood">Wood Balusters</option>
            <option value="metal">Metal Spindles</option>
            <option value="cable">Cable</option>
            <option value="glass">Glass Panels</option>
          </select>
        </label>
        <label>Material / Finish:
          <select id="material">
            <option value="oak">Oak / Wood</option>
            <option value="pine">Pine / Softwood</option>
            <option value="black">Black Metal</option>
            <option value="stainless">Stainless Steel</option>
            <option value="aluminum">Aluminum</option>
            <option value="clear">Clear Glass</option>
            <option value="frosted">Frosted Glass</option>
          </select>
        </label>
        <label>Color: <input type="color" id="color" value="#8B4513"></label>
        <label>Baluster / Infill Spacing (inches, center-to-center approx): <input type="number" id="spacing" value="4.5" min="3" max="8" step="0.25"></label>
        <button onclick="updateDesign()">Update Design</button>
        <div class="note">
          <strong>Code reminder (typical residential IRC):</strong> Guards often 36" min on landings/balconies; handrails 34–38" on stairs. Openings generally ≤4" sphere. Always check local codes and use proper structural posts/hardware.
        </div>
      </div>
      <div class="output">
        <div id="canvas-container"></div>
        <div id="parts-list"></div>
        <div class="custom-search">
          <input type="text" id="customQuery" placeholder="Custom search (e.g., oak handrail, metal newel post)...">
          <button onclick="searchCustom()">Search Sources</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    let scene, camera, renderer, controls, railingGroup;

    function init() {
      const container = document.getElementById('canvas-container');
      scene = new THREE.Scene();
      scene.background = new THREE.Color(0xe8e8e8);

      camera = new THREE.PerspectiveCamera(45, container.clientWidth / container.clientHeight, 0.1, 100);
      camera.position.set(8, 4, 12);

      renderer = new THREE.WebGLRenderer({ antialias: true });
      renderer.setSize(container.clientWidth, container.clientHeight);
      renderer.shadowMap.enabled = true;
      container.appendChild(renderer.domElement);

      controls = new THREE.OrbitControls(camera, renderer.domElement);
      controls.enableDamping = true;
      controls.target.set(5, 1.5, 0);

      // Lights
      scene.add(new THREE.AmbientLight(0xffffff, 0.6));
      const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
      dirLight.position.set(10, 15, 10);
      dirLight.castShadow = true;
      scene.add(dirLight);

      // Floor
      const floor = new THREE.Mesh(
        new THREE.PlaneGeometry(40, 20),
        new THREE.MeshStandardMaterial({ color: 0xcccccc, roughness: 0.8 })
      );
      floor.rotation.x = -Math.PI / 2;
      floor.receiveShadow = true;
      scene.add(floor);

      railingGroup = new THREE.Group();
      scene.add(railingGroup);

      window.addEventListener('resize', onResize);
      animate();
      updateDesign();
    }

    function onResize() {
      const container = document.getElementById('canvas-container');
      camera.aspect = container.clientWidth / container.clientHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(container.clientWidth, container.clientHeight);
    }

    function animate() {
      requestAnimationFrame(animate);
      controls.update();
      renderer.render(scene, camera);
    }

    function clearGroup(group) {
      while (group.children.length > 0) {
        const obj = group.children[0];
        if (obj.geometry) obj.geometry.dispose();
        if (obj.material) {
          if (Array.isArray(obj.material)) obj.material.forEach(m => m.dispose());
          else obj.material.dispose();
        }
        group.remove(obj);
      }
    }

    function createMaterial(colorHex, style, materialType) {
      const isMetal = ['metal', 'cable'].includes(style) || ['black', 'stainless', 'aluminum'].includes(materialType);
      const isGlass = style === 'glass';
      return new THREE.MeshStandardMaterial({
        color: new THREE.Color(colorHex),
        metalness: isMetal ? 0.7 : 0.05,
        roughness: isMetal ? 0.3 : 0.6,
        transparent: isGlass,
        opacity: isGlass ? 0.4 : 1
      });
    }

    function updateDesign() {
      const lengthFt = parseFloat(document.getElementById('length').value) || 10;
      const heightIn = parseFloat(document.getElementById('height').value) || 36;
      const style = document.getElementById('style').value;
      const materialType = document.getElementById('material').value;
      const color = document.getElementById('color').value;
      const spacingIn = parseFloat(document.getElementById('spacing').value) || 4.5;

      const length = lengthFt; // units in feet
      const height = heightIn / 12;
      const spacing = spacingIn / 12;

      clearGroup(railingGroup);
      const mat = createMaterial(color, style, materialType);

      // Posts (ends + intermediates roughly every 6-8 ft)
      const numPosts = Math.max(2, Math.ceil(length / 6) + 1);
      const postSpacing = length / (numPosts - 1);
      for (let i = 0; i < numPosts; i++) {
        const post = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.12, height + 0.3, 16), mat);
        post.position.set(i * postSpacing, height / 2, 0);
        post.castShadow = true;
        railingGroup.add(post);
      }

      // Handrail
      const handrail = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.08, length, 16), mat);
      handrail.rotation.z = Math.PI / 2;
      handrail.position.set(length / 2, height, 0);
      handrail.castShadow = true;
      railingGroup.add(handrail);

      // Base rail (for non-glass)
      if (style !== 'glass') {
        const baseRail = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, length, 12), mat);
        baseRail.rotation.z = Math.PI / 2;
        baseRail.position.set(length / 2, 0.15, 0);
        railingGroup.add(baseRail);
      }

      // Infills
      if (style === 'wood' || style === 'metal') {
        const numBalusters = Math.floor(length / spacing) - 1;
        for (let i = 1; i <= numBalusters; i++) {
          const x = i * spacing;
          if (x >= length - 0.2) break;
          const bal = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.03, height - 0.3, 8), mat);
          bal.position.set(x, height / 2, 0);
          bal.castShadow = true;
          railingGroup.add(bal);
        }
      } else if (style === 'cable') {
        // Horizontal cables
        for (let h = 0.4; h < height - 0.2; h += 0.25) {
          const cable = new THREE.Mesh(new THREE.CylinderGeometry(0.01, 0.01, length, 6), mat);
          cable.rotation.z = Math.PI / 2;
          cable.position.set(length / 2, h, 0);
          railingGroup.add(cable);
        }
      } else if (style === 'glass') {
        // Glass panels between posts
        for (let i = 0; i < numPosts - 1; i++) {
          const panelWidth = postSpacing - 0.3;
          const panel = new THREE.Mesh(new THREE.BoxGeometry(panelWidth, height - 0.4, 0.05), mat);
          panel.position.set(i * postSpacing + postSpacing / 2, height / 2, 0);
          railingGroup.add(panel);
        }
      }

      // Update parts list & searches
      updatePartsList(lengthFt, heightIn, style, materialType, spacingIn, numPosts);
    }

    function updatePartsList(lengthFt, heightIn, style, materialType, spacingIn, numPosts) {
      const length = lengthFt;
      const numBalusters = style === 'wood' || style === 'metal' ? Math.max(0, Math.floor(length * 12 / spacingIn) - 1) : 0;
      const numCables = style === 'cable' ? Math.floor((heightIn / 12 - 0.6) / 0.25) : 0;
      const numPanels = style === 'glass' ? numPosts - 1 : 0;

      const parts = [
        { name: `Handrail (${materialType})`, qty: `${Math.ceil(length)} ft`, query: `${materialType} indoor stair handrail ${Math.ceil(length)}ft` },
        { name: style !== 'glass' ? 'Base / Shoe Rail' : 'Bottom track / clips', qty: `${Math.ceil(length)} ft`, query: `${materialType} railing base rail shoe` },
        { name: 'Newel / End Posts', qty: numPosts, query: `${materialType} newel post stair railing indoor` },
        { name: style === 'wood' || style === 'metal' ? 'Balusters / Spindles' : style === 'cable' ? 'Cable runs + hardware' : 'Glass panels + clamps', 
          qty: style === 'wood' || style === 'metal' ? numBalusters : style === 'cable' ? `${numCables} cables` : numPanels, 
          query: style === 'wood' || style === 'metal' ? `${materialType} stair balusters spindles` : style === 'cable' ? 'cable railing kit indoor' : `${materialType} glass railing panels clamps` },
        { name: 'Post Caps / Finials', qty: numPosts, query: `railing post cap ${materialType}` },
        { name: 'Brackets, screws, hardware kit', qty: '1+ set', query: 'stair railing brackets hardware kit' }
      ];

      let html = `<h3>Estimated Parts List</h3><table><tr><th>Part</th><th>Qty</th><th>Search Sources</th></tr>`;
      parts.forEach(p => {
        html += `<tr><td>${p.name}</td><td>${p.qty}</td><td>
          <div class="search-btns">
            <button onclick="openSearch('${encodeURIComponent(p.query)}', 'google')">Google Shopping</button>
            <button onclick="openSearch('${encodeURIComponent(p.query)}', 'amazon')">Amazon</button>
            <button onclick="openSearch('${encodeURIComponent(p.query)}', 'homedepot')">Home Depot</button>
            <button onclick="openSearch('${encodeURIComponent(p.query)}', 'lowes')">Lowe's</button>
          </div>
        </td></tr>`;
      });
      html += `</table><p><strong>Total approximate length covered:</strong> ${length} ft at ${heightIn}" height. Style: ${style}.</p>`;
      document.getElementById('parts-list').innerHTML = html;
    }

    function openSearch(query, source) {
      const q = decodeURIComponent(query);
      let url;
      switch (source) {
        case 'amazon': url = `https://www.amazon.com/s?k=${encodeURIComponent(q)}`; break;
        case 'homedepot': url = `https://www.homedepot.com/s/${encodeURIComponent(q)}`; break;
        case 'lowes': url = `https://www.lowes.com/search?searchTerm=${encodeURIComponent(q)}`; break;
        default: url = `https://www.google.com/search?tbm=shop&q=${encodeURIComponent(q)}`;
      }
      window.open(url, '_blank');
    }

    function searchCustom() {
      const q = document.getElementById('customQuery').value.trim();
      if (q) openSearch(encodeURIComponent(q), 'google');
    }

    init();
  </script>
</body>
</html>
