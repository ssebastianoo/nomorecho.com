<script lang="ts">
	const figures = [
		{ value: "4", suffix: "", label: "musicisti" },
		{ value: "5", suffix: "+ batt.", label: "canali in ingresso" },
		{ value: "3", suffix: "", label: "microfoni voce" },
		{ value: "2", suffix: "", label: "punti corrente 230 V" }
	];

	const members = [
		{
			position: "sinistra",
			name: "Luca",
			surname: "Capodaglio",
			role: "Basso elettrico + backing vocals",
			gear: "amp · pedaliera · mic"
		},
		{
			position: "centro",
			name: "Samantha",
			surname: "Fardin",
			role: "Voce principale",
			gear: "mic",
			lead: true
		},
		{
			position: "destra",
			name: "Sebastiano",
			surname: "Girotto",
			role: "Chitarra elettrica + backing vocals",
			gear: "amp · pedaliera · mic"
		},
		{
			position: "dietro",
			name: "Alvise",
			surname: "Zurlandi",
			role: "Batteria · 2 tom + doppio pedale",
			gear: "batteria"
		}
	];

	const inputs = [
		{
			channel: "1",
			source: "Basso elettrico",
			connection: "Pedaliera → amp basso → uscita DI / XLR mixer",
			fallback: "senza amp: pedaliera → DI box → XLR mixer",
			who: "Luca · sx",
			stand: "No"
		},
		{
			channel: "2",
			source: "Chitarra elettrica",
			connection: "Pedaliera → amp chitarra → mic o line out, a scelta del fonico",
			fallback: "senza amp: pedaliera → DI box → XLR mixer",
			who: "Sebastiano · dx",
			stand: "No"
		},
		{
			channel: "3",
			source: "Voce principale",
			connection: "Microfono dinamico → XLR mixer",
			who: "Samantha · centro",
			stand: "Sì",
			vocal: true
		},
		{
			channel: "4",
			source: "Backing vocals",
			connection: "Microfono dinamico → XLR mixer",
			who: "Luca · sx",
			stand: "Sì",
			vocal: true
		},
		{
			channel: "5",
			source: "Backing vocals",
			connection: "Microfono dinamico → XLR mixer",
			who: "Sebastiano · dx",
			stand: "Sì",
			vocal: true
		},
		{
			channel: "dr",
			source: "Batteria",
			connection: "Microfonazione a discrezione del fonico, in base a sala e impianto",
			who: "Alvise · dietro",
			stand: "No",
			drums: true
		}
	];

	const ours = [
		{ quantity: "1×", item: "Chitarra elettrica" },
		{ quantity: "1×", item: "Basso elettrico" },
		{ quantity: "2×", item: "Pedaliere (basso e chitarra)", note: "alimentate, serve corrente" },
		{ quantity: "1×", item: "Microfono Yamaha DM-105" },
		{ quantity: "1×", item: "Microfono Sennheiser e835" },
		{ quantity: "—", item: "Piatti della batteria" },
		{ quantity: "1×", item: "Rullante" },
		{ quantity: "1×", item: "Doppio pedale" }
	];

	const needed = [
		{
			quantity: "1×",
			item: "Amplificatore per chitarra elettrica",
			note: "se manca: chitarra in DI",
			tag: "richiesto",
			must: true
		},
		{
			quantity: "1×",
			item: "Amplificatore per basso elettrico",
			note: "se manca: basso in DI",
			tag: "richiesto",
			must: true
		},
		{
			quantity: "1–3×",
			item: "Microfoni dinamici per voce",
			note: "almeno 1 (oltre ai nostri 2); preferiamo 3 del service",
			tag: "min. 1",
			must: true
		},
		{
			quantity: "1×",
			item: "Batteria (shell kit + hardware)",
			note: "cassa, 2 tom, timpano, aste per piatti, sgabello",
			tag: "richiesto",
			must: true
		},
		{
			quantity: "2×",
			item: "DI box",
			note: "solo se basso e/o chitarra non hanno l'amp",
			tag: "se serve"
		},
		{
			quantity: "—",
			item: "Aste microfono e cavi XLR / jack per tutti i canali",
			tag: "standard"
		}
	];

	const gearLists = [
		{ title: "portiamo noi", items: ours },
		{ title: "chiediamo al service", items: needed }
	];
</script>

<svelte:head>
	<title>nomorecho – scheda tecnica</title>
</svelte:head>

{#snippet heading(number: string, title: string)}
	<div class="mb-4 flex items-baseline gap-3 print:mb-2">
		<span class="text-2xl text-pink-arc">{number}</span>
		<h2 class="text-4xl tracking-wide print:text-3xl">{title}</h2>
		<span class="flex-1 border-b border-black/20"></span>
	</div>
{/snippet}

<div
	class="scheda flex min-h-svh flex-col justify-between gap-12 p-2 print:block print:p-0"
	lang="it"
>
	<main class="mx-auto w-full max-w-4xl print:max-w-none">
		<section class="sheet">
			<header class="flex flex-wrap items-end justify-between gap-x-8 gap-y-4">
				<div>
					<a href="/" class="inline-block transition-opacity hover:opacity-80">
						<div class="-space-y-9">
							<p class="text-6xl leading-15 tracking-wide">nomorecho</p>
							<p class="text-6xl leading-15 tracking-wide opacity-50" aria-hidden="true">
								nomorecho
							</p>
							<p class="text-6xl leading-15 tracking-wide opacity-30" aria-hidden="true">
								nomorecho
							</p>
							<p class="text-6xl leading-15 tracking-wide opacity-10" aria-hidden="true">
								nomorecho
							</p>
						</div>
					</a>
					<a
						href="/"
						class="mt-2 flex w-fit items-center gap-1 text-2xl tracking-wide opacity-70 hover:underline hover:opacity-100 print:hidden"
					>
						<svg
							xmlns="http://www.w3.org/2000/svg"
							width="24"
							height="24"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							stroke-linecap="round"
							stroke-linejoin="round"
							aria-hidden="true"><path d="m12 19-7-7 7-7" /><path d="M19 12H5" /></svg
						>
						home
					</a>
				</div>
				<div class="sm:text-right">
					<h1 class="text-5xl tracking-wide text-pink-arc">scheda tecnica</h1>
					<p class="text-2xl">band · 4 elementi</p>
					<p class="text-xl opacity-60">novembre 2026</p>
				</div>
			</header>

			<dl class="mt-8 grid grid-cols-2 border-y border-black sm:grid-cols-4 print:mt-4">
				{#each figures as figure (figure.label)}
					<div class="flex flex-col-reverse py-3 text-center print:py-1">
						<dt class="text-xl opacity-60">{figure.label}</dt>
						<dd class="text-5xl">
							{figure.value}
							{#if figure.suffix}
								<span class="text-2xl">{figure.suffix}</span>
							{/if}
						</dd>
					</div>
				{/each}
			</dl>

			<div class="mt-10 print:mt-6">
				{@render heading("01", "formazione")}
				<ul class="grid grid-cols-1 gap-3 sm:grid-cols-2 md:grid-cols-4 print:grid-cols-4">
					{#each members as member (member.surname)}
						<li class="flex flex-col items-start rounded border border-black p-3">
							<span class={`rounded px-1 text-lg ${member.lead ? "bg-pink-arc" : "bg-black/10"}`}>
								{member.position}
							</span>
							<h3 class="mt-2 text-3xl leading-none">{member.name}<br />{member.surname}</h3>
							<p class="mt-2 mb-3 text-xl leading-tight">{member.role}</p>
							<p class="mt-auto w-full border-t border-dashed border-black/30 pt-1 text-lg">
								{member.gear}
							</p>
						</li>
					{/each}
				</ul>
				<p class="mt-2 text-lg opacity-60">
					Posizioni indicate guardando dal palco verso il pubblico.
				</p>
			</div>

			<div class="mt-10 print:mt-6">
				{@render heading("02", "input list")}
				<p class="mb-4 text-xl leading-tight print:mb-2">
					Basso e chitarra escono dai rispettivi amplificatori. Se gli amp non sono disponibili,
					entrambi possono andare direttamente in DI dalla pedaliera.
				</p>
				<table class="block w-full text-left sm:table">
					<thead class="sr-only sm:not-sr-only sm:table-header-group">
						<tr class="border-b border-black text-lg">
							<th class="pr-3 pb-1 font-normal">ch</th>
							<th class="pr-3 pb-1 font-normal">sorgente</th>
							<th class="pr-3 pb-1 font-normal">collegamento</th>
							<th class="pr-3 pb-1 font-normal">chi / dove</th>
							<th class="pb-1 font-normal">asta</th>
						</tr>
					</thead>
					<tbody class="block sm:table-row-group">
						{#each inputs as input (input.channel)}
							<tr
								class="grid grid-cols-[3rem_1fr] border-b border-black/20 py-3 text-xl leading-tight sm:table-row"
							>
								<td class="row-span-4 align-top sm:w-12 sm:py-2 sm:pr-3 print:py-1.5">
									<span
										class={`inline-flex size-8 items-center justify-center rounded-full ${
											input.drums
												? "border border-dashed border-black"
												: input.vocal
													? "bg-pink-arc"
													: "bg-black text-[#FFF6E3]"
										}`}
									>
										{input.channel}
									</span>
								</td>
								<td class="text-2xl sm:py-2 sm:pr-3 sm:align-top sm:text-xl print:py-1.5">
									{input.source}
								</td>
								<td class="sm:py-2 sm:pr-3 sm:align-top print:py-1.5">
									{input.connection}
									{#if input.fallback}
										<span class="mt-1 block text-lg opacity-60">↳ {input.fallback}</span>
									{/if}
								</td>
								<td class="mt-1 sm:py-2 sm:pr-3 sm:align-top sm:whitespace-nowrap print:py-1.5">
									{input.who}
								</td>
								<td class="sm:py-2 sm:align-top sm:whitespace-nowrap print:py-1.5">
									<span class="opacity-60 sm:hidden">asta:</span>
									{input.stand}
								</td>
							</tr>
						{/each}
					</tbody>
				</table>
			</div>
		</section>

		<section class="sheet mt-10 print:mt-0">
			{@render heading("03", "stage plot")}
			<div class="overflow-x-auto rounded border border-black">
				<svg
					viewBox="0 0 720 352"
					class="block w-full min-w-160 print:min-w-0"
					role="img"
					aria-label="Stage plot: Luca (basso) a sinistra, Samantha (voce) al centro, Sebastiano (chitarra) a destra, Alvise (batteria) dietro. Tre microfoni voce e tre spie in prima linea, amplificatori e prese 230 V ai lati."
				>
					<defs>
						<pattern
							id="hatch"
							width="6"
							height="6"
							patternUnits="userSpaceOnUse"
							patternTransform="rotate(45)"
						>
							<line x1="0" y1="0" x2="0" y2="6" class="stroke-pink-arc" stroke-width="3" />
						</pattern>
					</defs>

					<!-- audience -->
					<rect width="720" height="34" />
					<text
						x="360"
						y="23"
						text-anchor="middle"
						fill="#FFF6E3"
						font-size="18"
						letter-spacing="4"
					>
						PUBBLICO
					</text>
					<!-- stage edge -->
					<line x1="20" y1="48" x2="700" y2="48" stroke="black" stroke-dasharray="2 4" />
					<g font-size="13" opacity="0.6" letter-spacing="2">
						<text x="26" y="340">SINISTRA</text>
						<text x="694" y="340" text-anchor="end">DESTRA</text>
					</g>

					<!-- monitors (wedges) -->
					<g font-size="13" text-anchor="middle">
						{#each [150, 360, 570] as x (x)}
							<g transform={`translate(${x},60)`}>
								<path d="M-26 0 H26 L18 14 H-18 Z" fill="url(#hatch)" stroke="black" />
								<text y="29">spia</text>
							</g>
						{/each}
					</g>

					<!-- vocal mics -->
					<g font-size="14">
						<circle cx="150" cy="108" r="7" class="fill-pink-arc" />
						<text x="163" y="113">ch4 · voce</text>
						<circle cx="360" cy="108" r="9" class="fill-pink-arc" />
						<text x="374" y="113">ch3 · voce</text>
						<circle cx="570" cy="108" r="7" class="fill-pink-arc" />
						<text x="583" y="113">ch5 · voce</text>
					</g>

					<!-- performers -->
					<g text-anchor="middle" font-size="15">
						<circle cx="150" cy="158" r="34" fill="none" stroke="black" stroke-width="1.5" />
						<text x="150" y="156">Luca</text>
						<text x="150" y="172" font-size="13" opacity="0.6">basso</text>

						<circle cx="360" cy="158" r="36" />
						<text x="360" y="156" fill="#FFF6E3">Samantha</text>
						<text x="360" y="172" font-size="13" fill="#FFF6E3" opacity="0.75">voce</text>

						<circle cx="570" cy="158" r="34" fill="none" stroke="black" stroke-width="1.5" />
						<text x="570" y="156" font-size="14">Sebastiano</text>
						<text x="570" y="172" font-size="13" opacity="0.6">chitarra</text>
					</g>

					<!-- pedalboards -->
					<g font-size="12" text-anchor="middle">
						<rect x="103" y="198" width="54" height="17" rx="2" fill="none" stroke="black" />
						<text x="130" y="210">pedali</text>
						<rect x="563" y="198" width="54" height="17" rx="2" fill="none" stroke="black" />
						<text x="590" y="210">pedali</text>
					</g>

					<!-- amps -->
					<g text-anchor="middle" font-size="14">
						<rect x="55" y="234" width="90" height="46" rx="3" />
						<text x="100" y="254" fill="#FFF6E3">amp basso</text>
						<text x="100" y="271" fill="#FFF6E3" font-size="12" opacity="0.75">ch1 · DI out</text>

						<rect x="575" y="234" width="90" height="46" rx="3" />
						<text x="620" y="254" fill="#FFF6E3">amp chitarra</text>
						<text x="620" y="271" fill="#FFF6E3" font-size="12" opacity="0.75"
							>ch2 · mic / line</text
						>
					</g>

					<!-- power -->
					<g font-size="13">
						<g class="fill-none stroke-pink-arc" stroke-width="1.5">
							<rect x="40" y="292" width="16" height="16" rx="2" />
							<rect x="664" y="292" width="16" height="16" rx="2" />
						</g>
						<g class="fill-pink-arc" text-anchor="middle">
							<text x="48" y="305">⚡</text>
							<text x="672" y="305">⚡</text>
						</g>
						<text x="63" y="304">230 V · amp + pedali</text>
						<text x="657" y="304" text-anchor="end">230 V · amp + pedali</text>
					</g>

					<!-- drum riser area -->
					<g font-size="11" text-anchor="middle">
						<rect
							x="250"
							y="204"
							width="220"
							height="142"
							rx="3"
							fill="none"
							stroke="black"
							stroke-dasharray="4 3"
						/>
						<text x="258" y="220" font-size="13" text-anchor="start" letter-spacing="1">
							BATTERIA
						</text>
						<!-- cymbals -->
						<g fill="none" stroke="black" stroke-opacity="0.5" stroke-dasharray="2 2">
							<circle cx="285" cy="250" r="16" />
							<circle cx="435" cy="250" r="18" />
							<circle cx="440" cy="300" r="13" />
						</g>
						<!-- kick -->
						<rect x="334" y="232" width="52" height="30" rx="3" />
						<text x="360" y="251" fill="#FFF6E3" font-size="13">cassa</text>
						<!-- toms -->
						<g fill="none" stroke="black" stroke-width="1.4">
							<circle cx="330" cy="276" r="12" />
							<circle cx="390" cy="276" r="12" />
						</g>
						<g class="fill-pink-arc/30" stroke="black" stroke-width="1.4">
							<circle cx="300" cy="292" r="12" />
							<circle cx="412" cy="300" r="15" />
						</g>
						<text x="330" y="280">t1</text>
						<text x="390" y="280">t2</text>
						<text x="300" y="296">sn</text>
						<text x="412" y="304">ft</text>
						<!-- drummer -->
						<circle cx="360" cy="308" r="18" fill="none" stroke="black" stroke-width="1.5" />
						<text x="360" y="312" font-size="13">Alvise</text>
						<text x="360" y="340" font-size="12" opacity="0.6">doppio pedale</text>
					</g>
				</svg>
			</div>
			<p class="mt-2 text-lg leading-tight opacity-60">
				Vista dal palco verso il pubblico · cerchi rosa = microfoni voce · tratteggio = piatti ·
				disposizione della batteria indicativa.
			</p>

			<div class="mt-10 print:mt-5">
				{@render heading("04", "materiale")}
				<div class="grid grid-cols-1 gap-8 sm:grid-cols-[1fr_1.25fr] print:gap-5">
					{#each gearLists as list (list.title)}
						<div>
							<h3 class="border-b border-black pb-1 text-2xl">{list.title}</h3>
							<ul>
								{#each list.items as entry (entry.item)}
									<li
										class="flex items-start gap-3 border-b border-black/20 py-2 text-xl leading-tight last:border-b-0 print:py-1"
									>
										<span class="min-w-10 shrink-0">{entry.quantity}</span>
										<span class="flex-1">
											{entry.item}
											{#if "note" in entry}
												<span class="block text-lg opacity-60">{entry.note}</span>
											{/if}
										</span>
										{#if "tag" in entry}
											<span
												class={`shrink-0 rounded px-1 text-base ${
													"must" in entry ? "bg-pink-arc" : "border border-dashed border-black/50"
												}`}
											>
												{entry.tag}
											</span>
										{/if}
									</li>
								{/each}
							</ul>
						</div>
					{/each}
				</div>
			</div>

			<div class="mt-10 grid grid-cols-1 gap-3 text-xl leading-tight sm:grid-cols-2 print:mt-5">
				<div class="rounded bg-black/5 p-4 print:p-3">
					<h3 class="mb-1 text-2xl">corrente</h3>
					<p>
						Servono <span class="rounded bg-pink-arc px-1">2 punti corrente 230 V</span>: uno a
						sinistra per amp basso e pedaliera di Luca, uno a destra per amp chitarra e pedaliera di
						Sebastiano.
					</p>
				</div>
				<div class="rounded bg-black/5 p-4 print:p-3">
					<h3 class="mb-1 text-2xl">monitor</h3>
					<p>
						Idealmente 3 spie in prima linea (sinistra, centro, destra) più un ascolto per la
						batteria. Ci adattiamo a quelle disponibili.
					</p>
				</div>
				<div class="rounded bg-black p-4 text-[#FFF6E3] sm:col-span-2 print:p-3">
					<h3 class="mb-1 text-2xl text-pink-arc">per i fonici con più band in scaletta</h3>
					<ul class="list-disc pl-5 marker:text-pink-arc">
						<li>Possiamo usare microfoni, aste, DI e canali già sul palco per le altre band</li>
						<li>Senza amp, basso e chitarra entrano in DI direttamente dalla pedaliera</li>
						<li>
							Possiamo suonare sulla batteria condivisa: portiamo piatti, rullante e doppio pedale
						</li>
					</ul>
				</div>
			</div>

			<p class="mt-10 text-right text-4xl text-pink-arc print:mt-4 print:text-3xl">
				grazie ✕ ci vediamo sul palco
			</p>
		</section>
	</main>

	<footer class="overflow-hidden whitespace-nowrap print:hidden" lang="en">
		<div class="footer-marquee text-4xl">
			<span>WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
			<span aria-hidden="true">WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
			<span aria-hidden="true">WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
			<span aria-hidden="true">WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
			<span aria-hidden="true">WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
			<span aria-hidden="true">WE WANTED TO USE SQUARE BRACKETS BUT DISTROKID DIDN'T LET US</span>
		</div>
	</footer>
</div>

<style>
	.footer-marquee {
		display: inline-flex;
		gap: 2rem;
		min-width: max-content;
		animation: marquee 40s linear infinite;
	}

	@keyframes marquee {
		from {
			transform: translateX(0);
		}
		to {
			transform: translateX(calc(-50% - 1rem));
		}
	}

	/* two A4 pages when printed or saved as pdf */
	@page {
		size: A4;
		margin: 0;
	}

	@media print {
		:global(html:has(.scheda)) {
			font-size: 11px;
			background-color: #fff6e3;
			-webkit-print-color-adjust: exact;
			print-color-adjust: exact;
		}

		.sheet {
			padding: 12mm 14mm;
			break-inside: avoid;
		}

		.sheet + .sheet {
			break-before: page;
		}
	}
</style>
