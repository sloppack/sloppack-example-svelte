<script>
  let value = $state(64)
</script>
<svg viewBox="0 0 640 420" color="#ffa786" role="img" aria-label="A constellation of looping orbits">
  <g transform="translate(320 210)" fill="none" stroke="currentColor">
    {#each Array(24) as _, i}
      <ellipse rx="186" ry={28 + i * 5} transform={'rotate(' + i * value / 10 + ')'} />
    {/each}
  </g>
</svg>
<label>Inclination <input type="range" min="0" max="100" bind:value={value}><output>{value}</output></label>
