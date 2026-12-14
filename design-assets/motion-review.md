# Motion and interaction review

Direct browser inspection, not an automated test suite. Mobile drawer measured351px wide at390px viewport, x39, full844px height. Body scroll locked; Escape closes and opener focus is restored. Reduced-motion drawer has zero active animations. Source has separate hamburger and close icons; no invented morph/parallax/reveals/3D. Entry300ms ease preserves observed motion;200ms exit fills an unmeasured gap. Keyboard activation is immediate.

The development server blocked local dev-only resources for the127.0.0.1 origin, leaving controls unhydrated in that environment. It is not used as release evidence. Production static output and native player are inspected independently. Native player is removed offscreen/on hidden-page and has a persistent direct-source fallback.


Production native-player verification passed: no iframe before request; official720×1280 video playing with readyState4 on desktop/currentTime1.245 and mobile/currentTime1.142. Zero iframes after offscreen; close removes player. Evidence: research/fisioterapier-varese/review/native-video-review.json and video-playing-{desktop,mobile}.png, both visually inspected.
