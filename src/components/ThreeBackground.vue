<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'

const canvasRef = ref<HTMLCanvasElement>()
let animationId: number
let renderer: THREE.WebGLRenderer
let scene: THREE.Scene
let camera: THREE.PerspectiveCamera
let particles: THREE.Points
let mouseX = 0
let mouseY = 0

function onMouseMove(e: MouseEvent) {
  mouseX = (e.clientX / window.innerWidth) * 2 - 1
  mouseY = -(e.clientY / window.innerHeight) * 2 + 1
}

function onResize() {
  if (!renderer || !camera) return
  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight)
}

onMounted(() => {
  if (!canvasRef.value) return

  // Scene
  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
  camera.position.z = 50

  renderer = new THREE.WebGLRenderer({
    canvas: canvasRef.value,
    alpha: true,
    antialias: true,
  })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))

  // Particles
  const count = 800
  const geometry = new THREE.BufferGeometry()
  const positions = new Float32Array(count * 3)
  const colors = new Float32Array(count * 3)
  const sizes = new Float32Array(count)

  const primaryColor = new THREE.Color(0x64ffda)
  const secondaryColor = new THREE.Color(0x8892b0)

  for (let i = 0; i < count; i++) {
    const i3 = i * 3
    positions[i3] = (Math.random() - 0.5) * 120
    positions[i3 + 1] = (Math.random() - 0.5) * 120
    positions[i3 + 2] = (Math.random() - 0.5) * 80

    const mixFactor = Math.random()
    const color = primaryColor.clone().lerp(secondaryColor, mixFactor)
    colors[i3] = color.r
    colors[i3 + 1] = color.g
    colors[i3 + 2] = color.b

    sizes[i] = Math.random() * 2 + 0.5
  }

  geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3))
  geometry.setAttribute('size', new THREE.BufferAttribute(sizes, 1))

  // Lines connecting nearby particles
  const lineMaterial = new THREE.LineBasicMaterial({
    color: 0x64ffda,
    transparent: true,
    opacity: 0.02,
  })

  const linePositions: number[] = []
  for (let i = 0; i < count; i++) {
    for (let j = i + 1; j < count; j++) {
      const dx = positions[i * 3]! - positions[j * 3]!
      const dy = positions[i * 3 + 1]! - positions[j * 3 + 1]!
      const dz = positions[i * 3 + 2]! - positions[j * 3 + 2]!
      const dist = Math.sqrt(dx * dx + dy * dy + dz * dz)
      if (dist < 8) {
        linePositions.push(
          positions[i * 3]!, positions[i * 3 + 1]!, positions[i * 3 + 2]!,
          positions[j * 3]!, positions[j * 3 + 1]!, positions[j * 3 + 2]!,
        )
      }
    }
  }

  if (linePositions.length > 0) {
    const lineGeometry = new THREE.BufferGeometry()
    lineGeometry.setAttribute('position', new THREE.Float32BufferAttribute(linePositions, 3))
    const lines = new THREE.LineSegments(lineGeometry, lineMaterial)
    scene.add(lines)
  }

  const material = new THREE.PointsMaterial({
    size: 1.2,
    vertexColors: true,
    transparent: true,
    opacity: 0.35,
    sizeAttenuation: true,
    blending: THREE.AdditiveBlending,
  })

  particles = new THREE.Points(geometry, material)
  scene.add(particles)

  // Animate
  const clock = new THREE.Clock()

  function animate() {
    animationId = requestAnimationFrame(animate)
    const elapsed = clock.getElapsedTime()

    particles.rotation.x = elapsed * 0.02 + mouseY * 0.1
    particles.rotation.y = elapsed * 0.03 + mouseX * 0.1

    const posAttr = particles.geometry.attributes.position
    if (posAttr) {
      const pos = posAttr.array as Float32Array
      for (let i = 0; i < count; i++) {
        const i3 = i * 3
        pos[i3 + 1]! += Math.sin(elapsed + positions[i3]!) * 0.003
      }
      posAttr.needsUpdate = true
    }

    renderer.render(scene, camera)
  }

  animate()

  window.addEventListener('mousemove', onMouseMove)
  window.addEventListener('resize', onResize)
})

onUnmounted(() => {
  cancelAnimationFrame(animationId)
  window.removeEventListener('mousemove', onMouseMove)
  window.removeEventListener('resize', onResize)
  renderer?.dispose()
})
</script>

<template>
  <canvas ref="canvasRef" class="three-bg" />
</template>

<style scoped>
.three-bg {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  pointer-events: none;
}
</style>
