<script setup>
import { ref } from "vue";

const markers = ref([]);
const board = ref(null);
const hoveredId = ref(null)
const redoStack = ref([])

function addMarker(event) {
  const rect = board.value.getBoundingClientRect();

  const x = Math.round(event.clientX - rect.left);
  const y = Math.round(event.clientY - rect.top);

  markers.value.push({
    id: markers.value.length + 1,
    x,
    y,
  });
  console.log("markers ->", markers.value);
}

function undo() {
  if (markers.value.length === 0) return

  const lastMarker = markers.value.pop()

  redoStack.value.push(lastMarker)
}

function redo() {
  if (redoStack.value.length === 0) return

  const marker = redoStack.value.pop()

  markers.value.push(marker)
}
</script>

<template>
  <div class="board" ref="board" @click="addMarker">
    <div
      v-for="marker in markers"
      :key="marker.id"
      class="marker"
      :style="{
        left: marker.x + 'px',
        top: marker.y + 'px',
      }"
      @mouseenter="hoveredId = marker.id"
      @mouseleave="hoveredId = null"
      @click.stop
    >
      <div v-if="hoveredId === marker.id" class="tooltip">
        <strong>Marker {{ marker.id }}</strong>
        <div><strong>X: </strong>{{ marker.x }}px <strong>Y: </strong>{{ marker.y }}px</div>
      </div>

      {{ marker.id }}
    </div>
  </div>

  <div class="controls">
    <button @click="undo" :disabled="markers.length === 0">
      Undo
    </button>

    <button @click="redo" :disabled="redoStack.length === 0">
      Redo
    </button>
  </div>
</template>

<style scoped>
.app {
  padding: 20px;
}

.board {
  width: 800px;
  height: 500px;
  margin: 96px auto 16px auto;
  border: 2px solid black;
  position: relative;
}

.marker {
  position: absolute;
  width: 30px;
  height: 30px;
  background: #2563eb;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transform: translate(-50%, -50%);
  cursor: pointer;
}

.tooltip {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);

  background: #172033;
  color: white;
  padding: 10px 12px;
  border-radius: 8px;

  width: max-content;
  font-size: 12px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.controls {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 15px;
  align-items: center;
}

button {
  padding: 8px 16px;
  cursor: pointer;
}

button:disabled {
  cursor: not-allowed;
  opacity: 0.5;
}
</style>
