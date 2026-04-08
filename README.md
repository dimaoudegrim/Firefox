# Firefox
Disclaimer: I used Perplexity for summerize the titles or description in this readme.

🛡️ Anti-Fingerprinting
*	Prevents websites from identifying your browser by randomizing or blocking fingerprinting signals (canvas, screen, fonts, etc.)
*	Randomizes canvas fingerprint daily so it changes regularly
*	Applies anti-fingerprinting in private browsing mode as well
*	Adds a letterbox frame around the viewport to standardize screen dimensions and prevent screen-size fingerprinting
*	Spoofs your browser language as English to avoid language-based identification
________________________________________
📍 Geolocation
*	Disables geolocation entirely — websites can't request your location
*	Disables Windows location provider specifically
*	Points the fallback geo URL to Mozilla's own service (not Google)
________________________________________
📡 Network & DNS
*	Disables HTTP/3 (QUIC protocol) — keeps connections on HTTP/2
*	Disables IPv6 DNS lookups — forces IPv4 only
*	Keeps DNS prefetching on (resolves domains before you click)
*	Stops speculative TCP connections when hovering over links
*	Shows full internationalized domain names in punycode — helps spot phishing with lookalike characters
*	DNS-over-HTTPS mode clears on browser shutdown
________________________________________
💾 Cache & Storage
*	Sets in-memory cache to ~4GB
*	Disables all disk cache — nothing is saved to the hard drive
*	Disables disk caching for SSL/HTTPS connections
*	Disables smart/dynamic disk cache sizing
*	Forces media in private browsing to use RAM cache only
________________________________________
🔒 Security & SSL
*	Requires valid OCSP certificate status checks — blocks sites with unverifiable certs
*	Enforces certificate pinning to prevent fake certificates
*	Disables SSL session identifiers — prevents session tracking across connections
*	Enables the DOM sanitizer to block malicious HTML injection
*	Disables WebRTC peer connections — prevents IP leaks via video/audio calls
________________________________________
🧹 Privacy Clearing (on Shutdown)
*	Clears browsing history, downloads, form data, and site settings when Firefox closes
*	Clears offline app data and open windows on shutdown
*	Clears all site data (cookies, storage) on shutdown
*	Resets DoH mode on shutdown
________________________________________
📊 Telemetry (All Disabled)
*	Turns off all data reporting to Mozilla: telemetry pings, usage stats, shutdown pings, new profile pings, hang reports, and experiment participation
________________________________________
🤖 AI / ML Features (All Disabled/Blocked)
*	Disables Firefox's built-in AI engine entirely
*	Blocks the AI sidebar chatbot
*	Disables AI-powered link preview summaries
*	Disables AI page assist and smart assist
*	Disables AI-based smart tab grouping
*	Blocks AI translations
*	Disables AI alt-text generation for PDFs
*	Hides all AI-related badges and menu items
________________________________________
🧠 First-Party Isolation
*	Isolates all browser data (cookies, cache) per domain — sites can't track you across domains
*	Blocks cross-site postMessage communication
*	Uses full site (scheme+host+port) as the isolation key
________________________________________
⚙️ Performance
*	Sets 32 content processes to match your 32-core CPU
*	Sets 32 isolated web processes for site security separation
*	Enables WebRender GPU-accelerated rendering and forces the compositor on
*	Forces hardware video decoding for better performance
*	Disables background tab EcoQoS energy throttling (keeps background tabs at full speed)
*	Enables smooth scroll physics
________________________________________
🌐 Browser UI & Address Bar
*	Shows full URLs without trimming
*	Limits address bar suggestions to 20 results
*	Disables browsing history, open tabs, shortcuts, search engine suggestions, and quick actions in the address bar
*	Disables session restore from crash
________________________________________
🔕 Device APIs (All Disabled)
*	Blocks websites from accessing: gamepad, battery status, microphone/camera (navigator), video stats, and device sensors
________________________________________
📄 Misc
*	Disables JavaScript inside PDFs
*	Disables PDF alt-text AI downloads
*	Disables reader mode auto-parsing
*	Disables web speech synthesis API
*	Disables add-on recommendations and browser discovery pane
*	Disables shield/opt-out studies by Mozilla
*	Disables shortcut favicons from being saved to disk
*	Disables the beforeunload event (no "are you sure you want to leave?" popups)
________________________________________
🧩 Add-ons
*	Checkpoint Harmony Endpoint — enterprise endpoint security
*	uBlock Origin — ad and tracker blocking
*	Startpage — private search engine (set as default, not an addon)
*	TrafficLight by Bitdefender — malicious site warnings
*	Browser Guard by Malwarebytes — mostly disabled
*	Firefox Multi-Account Containers — site isolation by container
________________________________________
🖥️ Custom UI Settings
*	Menu bar enabled, bookmarks toolbar hidden, sidebar hidden
*	Light theme, contrast off
*	PDFs saved to disk instead of opening in browser
*	Extension and feature recommendations while browsing disabled
*	Homepage set to Startpage, new tab set to blank
*	All Firefox home content widgets (search, shortcuts) hidden
*	Search suggestions, recent searches, and all address bar suggestion types disabled
*	Google, Bing, DuckDuckGo, and Wikipedia removed from search shortcuts
*	Enhanced Tracking Protection set to Strict
*	Cookies and history cleared on close
*	Password saving, payment autofill, and form history disabled
*	All permissions (location, camera, mic, notifications, VR) blocked by default
*	Mozilla data sharing fully disabled
*	HTTPS-Only mode enabled in all windows
*	DNS-over-HTTPS managed by registry policy
*	AI enhancements blocked globally

