# My-UI
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Nexaprint Technologies — Generative AI built for your business</title>
  <meta name="description" content="Nexaprint Technologies Pvt Ltd builds custom generative AI products, LLM integrations and automation for businesses.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700&family=Instrument+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body { font-family: 'Instrument Sans', system-ui, sans-serif; }
    .display { font-family: 'Bricolage Grotesque', 'Instrument Sans', system-ui, sans-serif; letter-spacing: -0.03em; }
    a:focus-visible, button:focus-visible { outline: 3px solid #FFC93C; outline-offset: 3px; }
    /* The one memorable moment: the answer prints out of the prompt slot */
    .paper { clip-path: inset(0 0 100% 0); animation: feed 2.6s 0.6s cubic-bezier(.4,0,.2,1) forwards; }
    @keyframes feed { to { clip-path: inset(0 0 0 0); } }
    .caret { animation: blink 1s steps(1) infinite; }
    @keyframes blink { 50% { opacity: 0; } }
    @media (prefers-reduced-motion: reduce) {
      .paper { animation: none; clip-path: none; }
      .caret { animation: none; }
    }
  </style>
</head>
<body class="bg-[#F6F7FB] text-[#151A3A] antialiased">
  <header class="border-b border-[#DDE0EE]">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-6 py-5">
      <a href="#" class="display text-xl font-bold">Nexasprint Technologies Private Limited</a>
      <nav class="hidden gap-8 text-sm text-[#4A5075] md:flex" aria-label="Main">
        <a href="#services" class="hover:text-[#151A3A]">What we build</a>
        <a href="#process" class="hover:text-[#151A3A]">How we work</a>
        <a href="#contact" class="hover:text-[#151A3A]">Contact</a>
      </nav>
      <a href="#contact" class="rounded-lg bg-[#151A3A] px-4 py-2 text-sm font-medium text-white">Book a call</a>
    </div>
  </header>

  <main>
    <!-- Hero -->
    <section class="mx-auto grid max-w-6xl items-center gap-14 px-6 py-20 md:grid-cols-2 md:py-28">
      <div>
        <h1 class="display text-5xl font-bold leading-[1.02] md:text-6xl">
          Generative AI and Tech Solutions, delivered as working software.
        </h1>
        <p class="mt-6 max-w-md text-lg leading-relaxed text-[#4A5075]">
          Nexaprint Technologies builds custom AI products, LLM integrations and automations that your team can use from the first week, not the first year.
        </p>
        <div class="mt-8 flex flex-wrap gap-3">
          <a href="#contact" class="rounded-lg bg-[#3B3BF5] px-7 py-3 text-sm font-semibold text-white">Talk to our team</a>
          <a href="#services" class="rounded-lg border border-[#C9CDE3] px-7 py-3 text-sm font-semibold">See what we build</a>
        </div>
      </div>

      <div class="mx-auto w-full max-w-md" role="img" aria-label="Example: a prompt asking for a customer reply draft, and the printed AI answer">
        <div class="rounded-xl bg-[#151A3A] p-5 text-sm text-white shadow-xl">
          <p class="text-xs text-[#9AA1D1]">Prompt</p>
          <p class="mt-2 leading-relaxed">Summarise this week's 212 support tickets and draft replies for the top three issues.<span class="caret ml-0.5 inline-block h-4 w-[2px] translate-y-0.5 bg-[#FFC93C]"></span></p>
        </div>
        <div class="mx-6 h-2 rounded-b bg-[#0B0F28]"></div>
        <div class="paper mx-8 -mt-px rounded-b-md border border-t-0 border-[#DDE0EE] bg-white px-5 pb-6 pt-5 shadow-md">
          <p class="text-xs font-semibold text-[#3B3BF5]">Output</p>
          <p class="mt-2 text-sm leading-relaxed text-[#2B3159]">Top issues: delayed refunds (38%), login loops (21%), invoice mismatch (14%).</p>
          <div class="mt-3 space-y-2">
            <div class="h-2 w-full rounded-full bg-[#E6E8F4]"></div>
            <div class="h-2 w-11/12 rounded-full bg-[#E6E8F4]"></div>
            <div class="h-2 w-8/12 rounded-full bg-[#E6E8F4]"></div>
          </div>
          <p class="mt-4 text-xs text-[#6A7099]">3 reply drafts ready for review</p>
        </div>
      </div>
    </section>

    <!-- Services -->
    <section id="services" class="border-t border-[#DDE0EE] bg-white">
      <div class="mx-auto max-w-6xl px-6 py-20">
        <h2 class="display max-w-xl text-3xl font-bold md:text-4xl">What we build with generative AI</h2>
        <p class="mt-3 max-w-xl text-[#4A5075]">Three kinds of projects, each scoped around a real task your team repeats today.</p>
        <div class="mt-10 grid gap-8 md:grid-cols-3">
          <article class="border-l-4 border-[#3B3BF5] pl-5">
            <h3 class="display text-xl font-bold">Custom AI products</h3>
            <p class="mt-2 text-sm leading-relaxed text-[#4A5075]">Chat assistants, content tools and copilots designed around your workflow, with your brand and your data.</p>
          </article>
          <article class="border-l-4 border-[#FFC93C] pl-5">
            <h3 class="display text-xl font-bold">LLM integration and RAG</h3>
            <p class="mt-2 text-sm leading-relaxed text-[#4A5075]">Connect language models to your documents, databases and internal tools so answers come from your own sources.</p>
          </article>
          <article class="border-l-4 border-[#151A3A] pl-5">
            <h3 class="display text-xl font-bold">Workflow automation</h3>
            <p class="mt-2 text-sm leading-relaxed text-[#4A5075]">Agents that read, draft, classify and route work such as tickets, invoices and reports, with a person approving the final step.</p>
          </article>
        </div>
      </div>
    </section>

    <!-- Process: a real sequence, so numbering is justified -->
    <section id="process" class="mx-auto max-w-6xl px-6 py-20">
      <h2 class="display text-3xl font-bold md:text-4xl">From idea to production in four steps</h2>
      <ol class="mt-10 grid gap-6 md:grid-cols-4">
        <li class="rounded-xl border border-[#DDE0EE] bg-white p-6">
          <p class="display text-2xl font-bold text-[#3B3BF5]">1</p>
          <h3 class="mt-3 font-semibold">Discover</h3>
          <p class="mt-1 text-sm leading-relaxed text-[#4A5075]">We pick one task worth automating and define what a good result looks like.</p>
        </li>
        <li class="rounded-xl border border-[#DDE0EE] bg-white p-6">
          <p class="display text-2xl font-bold text-[#3B3BF5]">2</p>
          <h3 class="mt-3 font-semibold">Prototype</h3>
          <p class="mt-1 text-sm leading-relaxed text-[#4A5075]">A working demo on your real data, so you judge the output, not a slide.</p>
        </li>
        <li class="rounded-xl border border-[#DDE0EE] bg-white p-6">
          <p class="display text-2xl font-bold text-[#3B3BF5]">3</p>
          <h3 class="mt-3 font-semibold">Ship</h3>
          <p class="mt-1 text-sm leading-relaxed text-[#4A5075]">We deploy it securely and train your team to use it.</p>
        </li>
        <li class="rounded-xl border border-[#DDE0EE] bg-white p-6">
          <p class="display text-2xl font-bold text-[#3B3BF5]">4</p>
          <h3 class="mt-3 font-semibold">Improve</h3>
          <p class="mt-1 text-sm leading-relaxed text-[#4A5075]">We track quality and cost, then tune prompts, models and data as usage grows.</p>
        </li>
      </ol>
    </section>

    <!-- Contact -->
    <section id="contact" class="bg-[#151A3A] text-white">
      <div class="mx-auto max-w-3xl px-6 py-20 text-center">
        <h2 class="display text-3xl font-bold md:text-4xl">Tell us the task you want off your team's plate</h2>
        <p class="mx-auto mt-3 max-w-md text-[#B8BEE6]">Send a short note. We reply within two working days with questions or a plan.</p>
        <!-- TODO: replace with your real email -->
        <a href="mailto:hello@nexaprint.example" class="mt-8 inline-block rounded-lg bg-[#FFC93C] px-8 py-3 text-sm font-semibold text-[#151A3A]">Email Nexaprint</a>
      </div>
    </section>
  </main>

  <footer class="border-t border-[#DDE0EE]">
    <div class="mx-auto flex max-w-6xl flex-col gap-2 px-6 py-8 text-sm text-[#6A7099] sm:flex-row sm:items-center sm:justify-between">
      <p class="display text-base font-bold text-[#151A3A]">Nexaprint</p>
      <p>Generative AI products and automation.</p>
      <p>© 2026 Nexaprint Technologies Pvt Ltd</p>
    </div>
  </footer>
</body>
</html>
