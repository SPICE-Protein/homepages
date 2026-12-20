<script lang="ts">
	const repositories = [
		{
			name: 'SPICE_GUI',
			kind: 'desktop workbench',
			description:
				'Desktop software for gene editing, protein design, project files, lab tools, and analysis.',
			link: 'https://github.com/SPICE-Protein/SPICE_GUI',
			position: 'gui'
		},
		{
			name: 'spd',
			kind: 'biological database',
			description:
				'Frontend for the SPICE Protein Database, connecting proteins, genes, pathways, plasmids, reagents, and cell lines.',
			link: 'https://github.com/SPICE-Protein/spd',
			position: 'spd'
		},
		{
			name: 'spice_model',
			kind: 'design model',
			description:
				'A physics-supervised model for designing proteins under changes in pH, temperature, and ionic strength.',
			link: 'https://github.com/SPICE-Protein/spice_model',
			position: 'model'
		},
		{
			name: 'spice_engine',
			kind: 'simulation engine',
			description:
				'A Rust molecular-dynamics engine for SPICE structural simulations and Python workflows.',
			link: 'https://github.com/SPICE-Protein/spice_engine',
			position: 'engine'
		},
		{
			name: 'training_monitor',
			kind: 'experiment tracker',
			description: 'Self-hosted tracking and refill execution for long model-training runs.',
			link: 'https://github.com/SPICE-Protein/training_monitor',
			position: 'monitor'
		},
		{
			name: 'GUI_Document_Server',
			kind: 'document server',
			description:
				'A self-hosted document server for SPICE GUI libraries, versions, leases, threads, and boards.',
			link: 'https://github.com/SPICE-Protein/GUI_Document_Server',
			position: 'docs'
		},
		{
			name: 'training_monitor_client',
			kind: 'monitor client',
			description: 'Client software for SPICE Training Monitor.',
			link: 'https://github.com/SPICE-Protein/training_monitor_client',
			position: 'client'
		},
		{
			name: 'spd_antigravity',
			kind: 'Antigravity plugin',
			description: 'A plugin port that brings the SPICE Protein Database to Antigravity.',
			link: 'https://github.com/SPICE-Protein/spd_antigravity',
			position: 'antigravity'
		},
		{
			name: 'spice_protein',
			kind: 'organization repository',
			description: 'Shared repository for SPICE Protein organization work.',
			link: 'https://github.com/SPICE-Protein/spice_protein',
			position: 'root'
		}
	];

	const questions = [
		'How does a protein fold as pH, temperature, or ionic strength changes?',
		'How much stability remains after those conditions change?',
		'Can a structural collapse identify a useful redesign?',
		'Can a physics engine provide feedback during model training?'
	];
</script>

<svelte:head>
	<title>SPICE Protein Organization</title>
	<meta
		name="description"
		content="SPICE Protein Organization — an open-source research organization for conditional protein engineering."
	/>
	<meta name="page-type" content="software" />
	<meta name="site-kind" content="software" />
	<meta property="og:title" content="SPICE Protein Organization" />
	<meta
		property="og:description"
		content="An open-source research organization for conditional protein engineering."
	/>
	<meta property="og:image" content="/images/spice-logo.png" />
	<meta name="theme-color" content="#95df58" />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<div class="page" id="top">
	<header class="masthead">
		<a class="brand" href="#top" aria-label="SPICE Protein Organization home">
			<img src="/images/spice-logo.png" alt="SPICE Protein pixel logo" />
			<span>SPICE Protein<br /><i>Organization</i></span>
		</a>
		<div class="masthead-note">conditional protein engineering / public repositories</div>
		<nav aria-label="Main navigation">
			<a href="#about">about</a>
			<a href="#projects">projects</a>
			<a href="#questions">questions</a>
			<a href="https://github.com/SPICE-Protein" target="_blank" rel="noreferrer">github ↗</a>
		</nav>
	</header>

	<main>
		<section class="hero" aria-labelledby="hero-title">
			<div class="hero-index">№ 00<br /><i>organization</i></div>
			<div class="hero-copy">
				<p class="hero-overline">an open-source organization for conditional protein engineering</p>
				<h1 id="hero-title">SPICE<br /><i>Protein</i></h1>
				<p class="hero-lede">
					SPICE builds models, software and biological infrastructure for proteins under changing
					conditions.
				</p>
			</div>
			<div class="hero-sticker sticker-green">
				<span>research focus</span>
				<strong>conditional<br />protein design</strong>
			</div>
			<div class="hero-logo-paper">
				<img src="/images/spice-logo.png" alt="SPICE Protein organization logo" />
				<span>SPICE / 001</span>
			</div>
			<div class="hero-photo" aria-hidden="true">
				<img
					src="/images/nature/mountain-snow.jpg"
					alt="Snow-covered mountain peaks above a layer of cloud"
				/>
				<span>field note / alps</span>
			</div>
			<div class="hero-scribble" aria-hidden="true">sequence<br />↘<br /><i>stability</i></div>
			<div class="hero-caption">
				sequence — structure — stability<br />under changing conditions
			</div>
			<div class="hero-tape" aria-hidden="true"></div>
		</section>

		<section class="manifesto" id="about" aria-labelledby="manifesto-title">
			<div class="section-number">01 / statement</div>
			<div class="manifesto-main">
				<h2 id="manifesto-title">Protein design<br /><i>under conditions.</i></h2>
				<p class="manifesto-lede">We treat the environment as part of the design problem.</p>
				<p>
					SPICE Protein Organization develops Open-source software and data for conditional protein
					engineering. The work connects physics-supervised models, local-first software, simulation
					engines and graph-based biological data.
				</p>
			</div>
			<div class="manifesto-scrap">
				<span>RESEARCH NOTE / 001</span>
				<p>include the condition<br />in the design loop</p>
				<i>pH · temperature · ionic strength</i>
			</div>
			<div class="manifesto-stamp">SPICE<br /><i>public code</i></div>
		</section>

		<section class="conditions" aria-labelledby="conditions-title">
			<div class="section-number">02 / the condition</div>
			<div class="condition-heading">
				<h2 id="conditions-title">Design the protein<br /><i>with the environment.</i></h2>
			</div>
			<div class="condition-sheet">
				<div class="sheet-top"><span>conditional variables</span><span>design inputs</span></div>
				<div class="sheet-rule"></div>
				<div class="axis"><span>pH</span><b></b><i>acidity</i></div>
				<div class="axis"><span>temperature</span><b></b><i>thermal range</i></div>
				<div class="axis"><span>ionic strength</span><b></b><i>salt concentration</i></div>
				<div class="sheet-bottom">conditions belong in the experiment</div>
			</div>
			<div class="condition-note">Change the conditions.<br /><i>Measure the response.</i></div>
		</section>

		<section class="projects" id="projects" aria-labelledby="projects-title">
			<div class="section-number">03 / repositories</div>
			<div class="projects-heading">
				<h2 id="projects-title">SPICE<br /><i>repositories.</i></h2>
				<p>Software and data for protein design, simulation, and training.</p>
			</div>
			<div class="repo-index">
				<div class="index-head">
					<span>repository index</span><span>SPICE-Protein / public</span>
				</div>
				{#each repositories as repo, i}
					<a class="repo repo-{repo.position}" href={repo.link} target="_blank" rel="noreferrer">
						<span class="repo-count">{String(i + 1).padStart(2, '0')}</span>
						<span class="repo-body">
							<strong>{repo.name}</strong>
							<em>{repo.kind}</em>
							<span>{repo.description}</span>
						</span>
						<span class="repo-arrow">↗</span>
					</a>
				{/each}
			</div>
			<div class="fork-note">
				This index lists repositories owned by SPICE Protein.<br /><i>
					Forked dependencies are excluded.
				</i>
			</div>
			<div class="landscape-strip" aria-hidden="true">
				<img
					src="/images/nature/valley-sun.jpg"
					alt="Green valley with a path between mountain slopes"
				/>
				<span>outside / inside / repeat</span>
			</div>
		</section>

		<section class="questions" id="questions" aria-labelledby="questions-title">
			<div class="section-number">04 / research questions</div>
			<div class="questions-heading">
				<h2 id="questions-title">Questions<br /><i>we test.</i></h2>
				<p>Questions that guide the models and software.</p>
			</div>
			<div class="question-paper">
				<div class="paper-label">SPICE / research questions</div>
				{#each questions as question, i}
					<div class="question-row">
						<span>{String(i + 1).padStart(2, '0')}</span>
						<p>{question}</p>
					</div>
				{/each}
			</div>
			<div class="question-tape" aria-hidden="true">change<br />one variable</div>
		</section>

		<section class="connect" aria-labelledby="connect-title">
			<div class="section-number">05 / database access</div>
			<div class="connect-mark">
				<img src="/images/spice-logo.png" alt="SPICE Protein pixel logo" />
			</div>
			<div class="connect-copy">
				<h2 id="connect-title">Connect to<br /><i>SPD.</i></h2>
				<p>
					SPD provides read-only access to proteins, genes, pathways, plasmids, reagents and cell
					lines through a graph-native database and an MCP server.
				</p>
				<a class="endpoint" href="https://d-mcp.spicebio.top/mcp" target="_blank" rel="noreferrer">
					<span>SPD / MCP</span><i>https://d-mcp.spicebio.top/mcp</i><b>↗</b>
				</a>
			</div>
			<div class="connect-note">read-only access<br /><i>via MCP</i></div>
		</section>

		<section class="closing" aria-labelledby="closing-title">
			<div class="closing-photo" aria-hidden="true">
				<img
					src="/images/nature/ridge-mist.jpg"
					alt="A rocky ridge partly covered by drifting mist"
				/>
			</div>
			<div class="closing-paper">
				<img src="/images/spice-logo.png" alt="SPICE Protein organization logo" />
				<div class="closing-copy">
					<p class="closing-small">SPICE Protein Organization</p>
					<h2 id="closing-title">Add some<br /><i>spice.</i></h2>
					<p>
						SPICE publishes source code, model artifacts, benchmark suites, and release
						documentation alongside its work.
					</p>
					<a href="https://github.com/SPICE-Protein" target="_blank" rel="noreferrer">
						View SPICE on GitHub ↗
					</a>
				</div>
				<span class="closing-index">END / 2025</span>
			</div>
		</section>
	</main>

	<footer class="footer">
		<div class="footer-brand">
			<img src="/images/spice-logo.png" alt="SPICE Protein pixel logo" />
			<p>SPICE Protein<br /><i>Organization</i></p>
		</div>
		<div class="footer-copy">open-source tools for conditional protein engineering</div>
		<div class="footer-links">
			<a href="https://github.com/SPICE-Protein" target="_blank" rel="noreferrer">github ↗</a>
			<a href="https://x.com/ByronConrad123" target="_blank" rel="noreferrer">x ↗</a>
			<a href="https://orcid.org/0009-0008-4750-0674" target="_blank" rel="noreferrer">orcid ↗</a>
		</div>
	</footer>
</div>

<style>
	@import url('https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&display=swap');

	:global(*) {
		box-sizing: border-box;
	}
	:global(html) {
		scroll-behavior: smooth;
	}
	:global(body) {
		margin: 0;
		background: #e6e3da;
		color: #171715;
		font-family: 'EB Garamond', serif;
		font-size: 18px;
	}
	:global(a) {
		color: inherit;
	}
	:global(::selection) {
		background: #95df58;
		color: #171715;
	}

	.page {
		min-height: 100vh;
		overflow: hidden;
		background: #e6e3da;
	}
	.masthead {
		position: relative;
		z-index: 5;
		display: grid;
		grid-template-columns: 1fr auto 1fr;
		align-items: center;
		min-height: 86px;
		padding: 13px clamp(20px, 5vw, 84px);
		border-bottom: 1px solid #171715;
	}
	.brand,
	.footer-brand {
		display: inline-flex;
		align-items: center;
		gap: 12px;
		text-decoration: none;
		line-height: 0.86;
	}
	.brand img {
		width: 42px;
		height: 42px;
		image-rendering: pixelated;
	}
	.brand span {
		font-size: 17px;
	}
	.brand i,
	.footer-brand i {
		font-size: 16px;
	}
	.masthead-note {
		font-size: 14px;
		font-style: italic;
	}
	nav {
		display: flex;
		justify-self: end;
		gap: 23px;
		font-size: 16px;
	}
	nav a {
		text-decoration: none;
		border-bottom: 1px solid transparent;
	}
	nav a:hover {
		border-color: #171715;
	}
	main {
		padding: 0 clamp(20px, 5vw, 84px);
	}
	section {
		position: relative;
	}
	.section-number {
		position: absolute;
		left: 0;
		top: 22px;
		font-size: 14px;
		font-style: italic;
	}
	h1,
	h2,
	p {
		margin-top: 0;
	}
	h1,
	h2 {
		font-weight: 400;
		line-height: 0.76;
		letter-spacing: -0.065em;
	}
	h1 i,
	h2 i {
		font-style: italic;
	}
	h2 {
		font-size: clamp(64px, 10vw, 148px);
	}

	.hero {
		min-height: calc(100svh - 86px);
		border-bottom: 1px solid #171715;
		background: #f0eee7;
		isolation: isolate;
		overflow: hidden;
	}
	.hero::before {
		content: '';
		position: absolute;
		inset: 0;
		z-index: 1;
		opacity: 0.5;
		background-image:
			radial-gradient(#171715 0.6px, transparent 0.7px),
			radial-gradient(#171715 0.45px, transparent 0.55px);
		background-position:
			0 0,
			7px 9px;
		background-size:
			11px 11px,
			13px 13px;
		mix-blend-mode: multiply;
		pointer-events: none;
	}
	.hero-photo {
		position: absolute;
		inset: 0;
		z-index: 0;
		overflow: hidden;
	}
	.hero-photo::after {
		content: '';
		position: absolute;
		inset: 0;
		background: rgba(8, 15, 21, 0.22);
	}
	.hero-photo img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
	}
	.hero-photo span {
		position: absolute;
		left: 16px;
		bottom: 15px;
		z-index: 1;
		color: #fff;
		font-size: 14px;
		font-style: italic;
	}
	.hero-copy {
		position: absolute;
		left: 17%;
		top: 17%;
		z-index: 2;
		color: #fff;
		text-shadow: 0 2px 16px rgba(0, 0, 0, 0.42);
	}
	.hero-overline {
		margin-bottom: 33px;
		font-size: 20px;
		font-style: italic;
	}
	h1 {
		margin-bottom: 32px;
		font-size: clamp(112px, 20vw, 310px);
	}
	.hero-lede {
		width: 260px;
		margin: 0;
		font-size: 25px;
		line-height: 0.95;
	}
	.hero-index {
		position: absolute;
		left: 0;
		top: 26px;
		z-index: 3;
		color: #fff;
		font-size: 16px;
		line-height: 0.9;
		text-shadow: 0 2px 12px rgba(0, 0, 0, 0.42);
	}
	.hero-sticker {
		position: absolute;
		left: 8%;
		top: 56%;
		z-index: 4;
		width: 158px;
		height: 151px;
		padding: 18px 16px;
		transform: rotate(-7deg);
		background: #95df58;
		box-shadow: 7px 8px 0 #171715;
		line-height: 0.82;
	}
	.hero-sticker span {
		display: block;
		margin-bottom: 22px;
		font-size: 15px;
		font-style: italic;
	}
	.hero-sticker strong {
		font-size: 28px;
		font-weight: 500;
	}
	.hero-logo-paper {
		position: absolute;
		right: 13%;
		top: 12%;
		z-index: 3;
		width: clamp(180px, 24vw, 300px);
		padding: 20px;
		background: #d4d2c7;
		transform: rotate(5deg);
		box-shadow: 9px 11px 0 rgba(23, 23, 21, 0.18);
	}
	.hero-logo-paper::before {
		content: '';
		position: absolute;
		inset: 9px;
		border: 1px solid #171715;
		pointer-events: none;
	}
	.hero-logo-paper img {
		display: block;
		width: 100%;
		image-rendering: pixelated;
		mix-blend-mode: multiply;
	}
	.hero-logo-paper span {
		display: block;
		margin-top: 11px;
		font-size: 14px;
	}
	.hero-scribble {
		position: absolute;
		right: 18%;
		bottom: 22%;
		z-index: 3;
		color: #fff;
		font-size: 40px;
		text-shadow: 0 2px 12px rgba(0, 0, 0, 0.42);
		line-height: 0.68;
		transform: rotate(-12deg);
	}
	.hero-caption {
		position: absolute;
		left: 50%;
		bottom: 27px;
		z-index: 3;
		color: #fff;
		font-size: 14px;
		font-style: italic;
		line-height: 0.8;
		transform: translateX(-50%);
	}
	.hero-tape {
		position: absolute;
		right: 0;
		bottom: -17px;
		width: 220px;
		height: 38px;
		background: rgba(220, 213, 181, 0.77);
		transform: rotate(3deg);
	}

	.manifesto {
		min-height: 800px;
		padding: 155px 11% 130px 21%;
		border-bottom: 1px solid #171715;
		background: #95df58;
	}
	.manifesto-main {
		position: relative;
		max-width: 790px;
	}
	.manifesto h2 {
		margin-bottom: 57px;
		font-size: clamp(72px, 12vw, 174px);
	}
	.manifesto-lede {
		margin-bottom: 23px;
		font-size: 31px;
		line-height: 0.85;
	}
	.manifesto-main > p:last-child {
		max-width: 495px;
		margin: 0;
		font-size: 22px;
		line-height: 0.94;
	}
	.manifesto-scrap {
		position: absolute;
		right: 8%;
		top: 210px;
		width: 220px;
		padding: 18px;
		background: #e6e3da;
		transform: rotate(6deg);
		box-shadow: 6px 7px 0 #171715;
	}
	.manifesto-scrap span {
		font-size: 13px;
	}
	.manifesto-scrap p {
		margin: 25px 0 18px;
		font-size: 24px;
		line-height: 0.82;
	}
	.manifesto-scrap i {
		font-size: 16px;
	}
	.manifesto-stamp {
		position: absolute;
		right: 12%;
		bottom: 13%;
		border: 2px solid #171715;
		padding: 12px 16px 9px;
		font-size: 27px;
		line-height: 0.74;
		transform: rotate(-11deg);
	}
	.manifesto-stamp i {
		font-size: 18px;
	}

	.conditions {
		min-height: 740px;
		padding: 156px 14% 120px 21%;
		border-bottom: 1px solid #171715;
		background: #e6e3da;
	}
	.condition-heading {
		max-width: 43%;
	}
	.condition-heading h2 {
		margin-bottom: 0;
		font-size: clamp(70px, 11vw, 160px);
	}
	.condition-sheet {
		position: absolute;
		right: 13%;
		top: 185px;
		width: min(410px, 32vw);
		padding: 21px;
		background: #f7f5ee;
		transform: rotate(-4deg);
		box-shadow: 10px 12px 0 rgba(23, 23, 21, 0.22);
	}
	.sheet-top,
	.sheet-bottom {
		display: flex;
		justify-content: space-between;
		font-size: 14px;
		font-style: italic;
	}
	.sheet-rule {
		height: 1px;
		margin: 17px 0 21px;
		background: #171715;
	}
	.axis {
		display: grid;
		grid-template-columns: 1fr 1fr auto;
		align-items: center;
		gap: 11px;
		min-height: 64px;
		border-bottom: 1px solid #171715;
		font-size: 20px;
	}
	.axis b {
		height: 10px;
		border-top: 2px solid #171715;
		border-bottom: 2px solid #171715;
	}
	.axis i {
		font-size: 15px;
	}
	.sheet-bottom {
		padding-top: 18px;
		display: block;
		text-align: right;
	}
	.condition-note {
		position: absolute;
		left: 9%;
		bottom: 105px;
		font-size: 27px;
		line-height: 0.78;
		transform: rotate(-5deg);
	}

	.projects {
		min-height: 1250px;
		padding: 155px 0 135px;
		border-bottom: 1px solid #171715;
		background: #f0eee7;
	}
	.projects-heading {
		display: flex;
		align-items: end;
		justify-content: space-between;
		padding-left: 21%;
		padding-right: 8%;
		margin-bottom: 53px;
	}
	.projects-heading h2 {
		margin-bottom: 0;
		font-size: clamp(67px, 10vw, 138px);
	}
	.projects-heading p {
		width: 150px;
		margin: 0 0 4px;
		font-size: 22px;
		font-style: italic;
		line-height: 0.8;
	}
	.repo-index {
		display: grid;
		grid-template-columns: repeat(12, 1fr);
		align-items: start;
		gap: 0;
		padding: 0 6%;
	}
	.index-head {
		grid-column: 1 / -1;
		display: flex;
		justify-content: space-between;
		padding: 0 0 9px;
		border-bottom: 1px solid #171715;
		font-size: 15px;
		font-style: italic;
	}
	.repo {
		position: relative;
		display: flex;
		min-height: 148px;
		padding: 16px 15px;
		border-right: 1px solid #171715;
		border-bottom: 1px solid #171715;
		text-decoration: none;
		transition:
			background 0.18s ease,
			color 0.18s ease,
			transform 0.18s ease;
	}
	.repo:hover {
		z-index: 3;
		background: #95df58;
		color: #171715;
		transform: translate(-3px, -3px);
		box-shadow: 5px 5px 0 #171715;
	}
	.repo-count {
		width: 28px;
		flex: 0 0 28px;
		font-size: 15px;
		font-style: italic;
	}
	.repo-body {
		display: flex;
		min-width: 0;
		flex-direction: column;
		gap: 4px;
		overflow-wrap: anywhere;
	}
	.repo-body strong {
		font-size: 25px;
		font-weight: 500;
		line-height: 0.84;
	}
	.repo-body em {
		font-size: 17px;
		line-height: 0.85;
	}
	.repo-body > span {
		margin-top: 9px;
		font-size: 16px;
		line-height: 0.88;
	}
	.repo-arrow {
		position: absolute;
		right: 13px;
		top: 12px;
		font-size: 20px;
	}
	.repo-gui {
		grid-column: 1 / 6;
		min-height: 202px;
		background: #171715;
		color: #f0eee7;
	}
	.repo-spd {
		grid-column: 6 / 10;
		min-height: 202px;
		background: #d4d2c7;
	}
	.repo-model {
		grid-column: 10 / 13;
		min-height: 202px;
		background: #95df58;
	}
	.repo-engine {
		grid-column: 1 / 4;
	}
	.repo-monitor {
		grid-column: 4 / 8;
	}
	.repo-docs {
		grid-column: 8 / 13;
		background: #d4d2c7;
	}
	.repo-client {
		grid-column: 1 / 5;
		background: #d4d2c7;
	}
	.repo-antigravity {
		grid-column: 5 / 9;
		background: #95df58;
	}
	.repo-root {
		grid-column: 9 / 13;
	}
	.fork-note {
		position: absolute;
		right: 7%;
		bottom: 63px;
		font-size: 16px;
		line-height: 0.8;
		transform: rotate(4deg);
	}
	.landscape-strip {
		position: relative;
		width: 76%;
		height: 220px;
		margin: 94px auto 0;
		overflow: hidden;
		transform: rotate(-1.5deg);
		box-shadow: 8px 10px 0 #171715;
	}
	.landscape-strip img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
	}
	.landscape-strip span {
		position: absolute;
		left: 16px;
		bottom: 13px;
		color: #fff;
		font-size: 16px;
		font-style: italic;
		text-shadow: 0 1px 5px rgba(0, 0, 0, 0.5);
	}

	.questions {
		min-height: 840px;
		padding: 155px 9% 125px 21%;
		border-bottom: 1px solid #171715;
		background: #d4d2c7;
	}
	.questions-heading {
		max-width: 43%;
	}
	.questions-heading h2 {
		margin-bottom: 37px;
		font-size: clamp(76px, 12vw, 170px);
	}
	.questions-heading p {
		font-size: 25px;
		font-style: italic;
	}
	.question-paper {
		position: absolute;
		right: 10%;
		top: 185px;
		width: min(490px, 37vw);
		padding: 20px 25px;
		background: #f7f5ee;
		transform: rotate(3deg);
		box-shadow: -9px 11px 0 #171715;
	}
	.paper-label {
		margin-bottom: 20px;
		font-size: 15px;
		font-style: italic;
	}
	.question-row {
		display: grid;
		grid-template-columns: 39px 1fr;
		gap: 10px;
		align-items: start;
		min-height: 100px;
		padding: 15px 0;
		border-top: 1px solid #171715;
	}
	.question-row span {
		font-size: 17px;
		font-style: italic;
	}
	.question-row p {
		margin: 0;
		font-size: 25px;
		line-height: 0.82;
	}
	.question-tape {
		position: absolute;
		left: 12%;
		bottom: 105px;
		width: 125px;
		padding: 12px 10px;
		background: #95df58;
		font-size: 24px;
		line-height: 0.76;
		transform: rotate(-9deg);
		box-shadow: 4px 5px 0 rgba(23, 23, 21, 0.72);
	}

	.connect {
		min-height: 710px;
		padding: 155px 8% 120px 21%;
		border-bottom: 1px solid #171715;
		background: #171715;
		color: #f0eee7;
	}
	.connect .section-number {
		color: #95df58;
	}
	.connect-mark {
		position: absolute;
		left: 8%;
		top: 230px;
		width: 172px;
		height: 172px;
		padding: 12px;
		background: #d4d2c7;
		transform: rotate(-6deg);
	}
	.connect-mark img {
		width: 100%;
		height: 100%;
		image-rendering: pixelated;
		mix-blend-mode: multiply;
	}
	.connect-copy h2 {
		margin-bottom: 42px;
		font-size: clamp(76px, 12vw, 172px);
	}
	.connect-copy h2 i {
		color: #95df58;
	}
	.connect-copy p {
		max-width: 410px;
		margin-bottom: 35px;
		font-size: 23px;
		line-height: 0.87;
	}
	.endpoint {
		position: relative;
		display: flex;
		align-items: center;
		gap: 18px;
		width: fit-content;
		max-width: 100%;
		padding: 11px 15px;
		border: 1px solid #f0eee7;
		text-decoration: none;
		font-size: 18px;
	}
	.endpoint span {
		color: #95df58;
	}
	.endpoint i {
		font-size: 16px;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}
	.endpoint b {
		font-weight: 400;
		font-size: 22px;
	}
	.connect-note {
		position: absolute;
		right: 9%;
		bottom: 115px;
		color: #95df58;
		font-size: 29px;
		line-height: 0.75;
		transform: rotate(7deg);
	}

	.closing {
		min-height: 690px;
		padding: 120px 8% 130px;
		background: #e6e3da;
	}
	.closing-photo {
		width: min(900px, 86%);
		height: 210px;
		margin: 0 auto 56px;
		overflow: hidden;
		transform: rotate(1.5deg);
		box-shadow: -8px 9px 0 #171715;
	}
	.closing-photo img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
		object-position: center 52%;
	}
	.closing-paper {
		position: relative;
		display: grid;
		grid-template-columns: 35% 1fr;
		gap: 5%;
		max-width: 900px;
		min-height: 410px;
		margin: auto;
		padding: clamp(30px, 6vw, 72px);
		background: #95df58;
		transform: rotate(-2deg);
		box-shadow: 12px 14px 0 #171715;
	}
	.closing-paper > img {
		width: min(250px, 100%);
		align-self: center;
		image-rendering: pixelated;
		mix-blend-mode: multiply;
	}
	.closing-small {
		margin-bottom: 38px;
		font-size: 16px;
	}
	.closing-copy h2 {
		margin-bottom: 30px;
		font-size: clamp(72px, 10vw, 138px);
	}
	.closing-copy > p:not(.closing-small) {
		max-width: 250px;
		margin-bottom: 29px;
		font-size: 21px;
		line-height: 0.85;
	}
	.closing-copy a {
		font-size: 19px;
		text-decoration-thickness: 1px;
		text-underline-offset: 4px;
	}
	.closing-index {
		position: absolute;
		right: 23px;
		bottom: 18px;
		font-size: 15px;
		font-style: italic;
	}
	.footer {
		display: grid;
		grid-template-columns: 1fr 1fr 1fr;
		align-items: center;
		gap: 20px;
		padding: 26px clamp(20px, 5vw, 84px);
		border-top: 1px solid #171715;
		background: #f0eee7;
	}
	.footer-brand img {
		width: 37px;
		height: 37px;
		image-rendering: pixelated;
	}
	.footer-brand p {
		margin: 0;
		font-size: 17px;
		line-height: 0.84;
	}
	.footer-copy {
		font-size: 16px;
		font-style: italic;
	}
	.footer-links {
		display: flex;
		justify-self: end;
		gap: 19px;
		font-size: 16px;
	}
	.footer-links a {
		text-decoration: none;
	}

	:global(a:focus-visible) {
		outline: 2px solid #e84d3b;
		outline-offset: 4px;
	}
	@media (prefers-reduced-motion: reduce) {
		:global(html) {
			scroll-behavior: auto;
		}
		*,
		*::before,
		*::after {
			transition: none !important;
		}
	}
	@media (max-width: 760px) {
		.masthead {
			grid-template-columns: 1fr auto;
			min-height: 74px;
			padding: 12px 20px;
		}
		.brand img {
			width: 34px;
			height: 34px;
		}
		.brand span {
			font-size: 15px;
		}
		.brand i {
			font-size: 14px;
		}
		.masthead-note,
		nav a:not(:last-child) {
			display: none;
		}
		nav {
			gap: 0;
			font-size: 16px;
		}
		main {
			padding: 0 20px;
		}
		.section-number {
			top: 17px;
			font-size: 14px;
		}
		.hero {
			min-height: 720px;
		}
		.hero-copy,
		.hero-logo-paper,
		.hero-sticker,
		.hero-scribble {
			max-width: calc(100% - 12px);
		}
		.hero-lede {
			max-width: 195px;
		}
		.hero-caption {
			max-width: 220px;
			line-height: 0.95;
		}
		.hero-copy {
			left: 8%;
			top: 18%;
		}
		.hero-overline {
			max-width: 155px;
			margin-bottom: 34px;
			font-size: 18px;
			line-height: 0.8;
		}
		h1 {
			font-size: clamp(105px, 29vw, 155px);
		}
		.hero-lede {
			width: 190px;
			font-size: 23px;
		}
		.hero-logo-paper {
			right: 4%;
			top: 12%;
			width: 145px;
			padding: 12px;
		}
		.hero-logo-paper span {
			font-size: 12px;
		}
		.hero-sticker {
			left: 7%;
			top: 60%;
			width: 135px;
			height: 130px;
		}
		.hero-sticker span {
			margin-bottom: 17px;
			font-size: 14px;
		}
		.hero-sticker strong {
			font-size: 25px;
		}
		.hero-scribble {
			right: 9%;
			bottom: 22%;
			font-size: 30px;
		}
		.hero-caption {
			left: 7%;
			bottom: 25px;
			transform: none;
			font-size: 13px;
		}
		.manifesto {
			min-height: 820px;
			padding: 125px 7% 100px;
		}
		.manifesto-main {
			max-width: 100%;
		}
		.manifesto-main > p:last-child {
			max-width: 100%;
		}
		.manifesto-scrap {
			max-width: calc(100% - 12px);
		}
		.manifesto h2,
		.condition-heading h2,
		.projects-heading h2,
		.questions-heading h2,
		.connect-copy h2 {
			font-size: clamp(65px, 21vw, 106px);
		}
		.manifesto-lede {
			font-size: 27px;
		}
		.manifesto-main > p:last-child {
			font-size: 21px;
		}
		.manifesto-scrap {
			right: 5%;
			top: 510px;
			width: 190px;
		}
		.manifesto-stamp {
			left: 5%;
			right: auto;
			bottom: 14%;
		}
		.conditions {
			min-height: 880px;
			padding: 125px 7% 100px;
		}
		.condition-heading,
		.questions-heading {
			max-width: 100%;
		}
		.condition-sheet {
			right: 7%;
			top: 415px;
			width: 86%;
			max-width: calc(100% - 12px);
		}
		.axis {
			grid-template-columns: minmax(55px, 0.8fr) minmax(42px, 1fr) auto;
			gap: 7px;
		}
		.axis i {
			font-size: 13px;
		}
		.condition-note {
			left: 7%;
			bottom: 37px;
			font-size: 24px;
		}
		.projects {
			min-height: 0;
			padding: 125px 0 125px;
		}
		.projects-heading {
			display: block;
			padding: 0 5%;
			margin-bottom: 45px;
		}
		.projects-heading p {
			width: auto;
			margin: 26px 0 0;
			font-size: 21px;
		}
		.repo-index {
			display: block;
			padding: 0 5%;
		}
		.index-head {
			margin-bottom: 0;
		}
		.repo {
			min-height: 150px;
			border-left: 1px solid #171715;
			padding-right: 40px;
		}
		.repo-count {
			flex-basis: 25px;
			width: 25px;
		}
		.repo-body strong {
			font-size: 23px;
			line-height: 0.88;
		}
		.repo-body > span {
			font-size: 17px;
			line-height: 0.95;
		}
		.repo-gui,
		.repo-spd,
		.repo-model,
		.repo-engine,
		.repo-monitor,
		.repo-docs,
		.repo-client,
		.repo-antigravity,
		.repo-root {
			min-height: 150px;
		}
		.fork-note {
			position: static;
			margin: 42px 7% 0;
		}
		.landscape-strip {
			width: 88%;
			height: 150px;
			margin-top: 76px;
		}
		.questions {
			min-height: 900px;
			padding: 125px 7% 100px;
		}
		.question-paper {
			position: relative;
			top: auto;
			right: auto;
			width: calc(100% - 8px);
			margin: 70px 4px 0;
			transform: rotate(2deg);
		}
		.question-row p {
			font-size: 23px;
			line-height: 0.9;
		}
		.question-tape {
			left: auto;
			right: 4%;
			bottom: 36px;
		}
		.connect {
			min-height: 820px;
			padding: 125px 7% 100px;
		}
		.connect-mark {
			left: auto;
			right: 7%;
			top: 115px;
			width: 115px;
			height: 115px;
		}
		.connect-copy {
			padding-top: 140px;
		}
		.connect-copy p {
			font-size: 21px;
		}
		.endpoint {
			display: block;
			width: 100%;
			padding-right: 42px;
			overflow-wrap: anywhere;
		}
		.endpoint i {
			display: block;
			margin-top: 5px;
			font-size: 14px;
			white-space: normal;
			word-break: break-word;
		}
		.endpoint b {
			position: absolute;
			right: 17px;
			margin-top: -23px;
		}
		.connect-note {
			right: 7%;
			bottom: 57px;
			font-size: 25px;
		}
		.closing {
			min-height: 600px;
			padding: 100px 5% 100px;
		}
		.closing-photo {
			width: 92%;
			height: 150px;
			margin-bottom: 45px;
		}
		.closing-paper {
			display: block;
			min-height: 470px;
			padding: 30px;
		}
		.closing-copy {
			max-width: 100%;
		}
		.closing-paper > img {
			width: 120px;
			margin-bottom: 30px;
		}
		.closing-small {
			margin-bottom: 27px;
		}
		.closing-copy h2 {
			font-size: 76px;
		}
		.closing-index {
			right: 17px;
			bottom: 14px;
		}
		.footer {
			grid-template-columns: 1fr;
			padding: 30px 20px;
		}
		.footer-copy {
			margin: 4px 0;
		}
		.footer-links {
			justify-self: start;
		}
	}
	@media (max-width: 360px) {
		.masthead {
			padding-inline: 14px;
		}
		.brand {
			gap: 8px;
		}
		.brand img {
			width: 30px;
			height: 30px;
		}
		.brand span,
		.brand i {
			font-size: 13px;
		}
		nav {
			font-size: 14px;
		}
		main {
			padding-inline: 14px;
		}
		.hero {
			min-height: 700px;
		}
		.hero-copy {
			left: 7%;
			top: 19%;
		}
		.hero-overline {
			max-width: 135px;
			font-size: 16px;
		}
		h1 {
			font-size: 91px;
		}
		.hero-lede {
			max-width: 155px;
			font-size: 20px;
		}
		.hero-logo-paper {
			right: 2%;
			top: 13%;
			width: 118px;
			padding: 9px;
		}
		.hero-sticker {
			left: 5%;
			top: 62%;
			width: 120px;
			height: 116px;
			padding: 14px 12px;
		}
		.hero-sticker span {
			margin-bottom: 13px;
			font-size: 12px;
		}
		.hero-sticker strong {
			font-size: 22px;
		}
		.hero-scribble {
			right: 6%;
			bottom: 23%;
			font-size: 26px;
		}
		.hero-caption {
			left: 5%;
			font-size: 12px;
		}
		.manifesto,
		.conditions,
		.questions,
		.connect {
			padding-inline: 6%;
		}
		.manifesto {
			min-height: 850px;
		}
		.manifesto h2,
		.condition-heading h2,
		.projects-heading h2,
		.questions-heading h2,
		.connect-copy h2 {
			font-size: 65px;
		}
		.manifesto-lede {
			font-size: 24px;
		}
		.manifesto-main > p:last-child,
		.connect-copy p {
			font-size: 19px;
		}
		.manifesto-scrap {
			right: 4%;
			top: 570px;
			width: 178px;
		}
		.conditions {
			min-height: 900px;
		}
		.condition-sheet {
			top: 430px;
			width: 90%;
		}
		.landscape-strip {
			height: 126px;
			margin-top: 68px;
		}
		.sheet-top {
			gap: 8px;
			font-size: 13px;
		}
		.axis {
			font-size: 18px;
		}
		.axis i {
			font-size: 11px;
		}
		.questions {
			min-height: 930px;
		}
		.question-paper {
			padding: 18px 16px;
		}
		.question-row {
			grid-template-columns: 28px minmax(0, 1fr);
			gap: 7px;
		}
		.question-row p {
			font-size: 21px;
		}
		.connect {
			min-height: 850px;
		}
		.connect-copy {
			padding-top: 125px;
		}
		.connect-mark {
			top: 105px;
			width: 98px;
			height: 98px;
		}
		.connect-note {
			font-size: 22px;
		}
		.closing {
			padding-inline: 4%;
		}
		.closing-photo {
			width: 94%;
			height: 125px;
		}
		.closing-paper {
			padding: 24px;
		}
		.closing-copy h2 {
			font-size: 70px;
		}
	}
</style>
