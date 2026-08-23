<h1 align="center">
  <svg width="500" height="150" viewBox="0 0 500 150" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <linearGradient id="gradient" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stop-color="#ff00cc">
          <animate attributeName="stop-color"
            values="#ff00cc;#3333ff;#00ffff;#ff00cc"
            dur="4s" repeatCount="indefinite"/>
        </stop>
        <stop offset="100%" stop-color="#3333ff">
          <animate attributeName="stop-color"
            values="#3333ff;#00ffff;#ff00cc;#3333ff"
            dur="4s" repeatCount="indefinite"/>
        </stop>
      </linearGradient>

      <filter id="glow">
        <feGaussianBlur stdDeviation="4" result="blur"/>
        <feMerge>
          <feMergeNode in="blur"/>
          <feMergeNode in="SourceGraphic"/>
        </feMerge>
      </filter>
    </defs>

    <path
      d="M 0 85 Q 62 35 125 85 T 250 85 T 375 85 T 500 85"
      fill="none"
      stroke="url(#gradient)"
      stroke-width="0"
    />

    <text
      x="50%"
      y="55%"
      text-anchor="middle"
      dominant-baseline="middle"
      font-family="Arial, sans-serif"
      font-size="80"
      font-weight="900"
      fill="url(#gradient)"
      filter="url(#glow)"
    >
      zuno

      <animateTransform
        attributeName="transform"
        type="translate"
        values="0 0; 0 -8; 0 0; 0 8; 0 0"
        dur="3s"
        repeatCount="indefinite"
      />
    </text>
  </svg>
</h1>
