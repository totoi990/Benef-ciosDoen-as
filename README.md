# Benef-ciosDoen-as
Benefícios das doenças
<!doctype html>

<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Doenças & Benefícios — Guia Rápido</title>
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#7dd3fc;--muted:#94a3b8;--glass:rgba(255,255,255,0.03)}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,Segoe UI,Roboto,Arial;background:linear-gradient(180deg,#071026 0%, #07152b 100%);color:#e6eef8}
    .container{max-width:1000px;margin:32px auto;padding:20px}
    header{display:flex;align-items:center;justify-content:space-between}
    h1{margin:0;font-size:28px}
    p.lead{color:var(--muted);margin-top:6px}
    .card{background:var(--card);border-radius:12px;padding:18px;margin-top:18px;box-shadow:0 6px 18px rgba(2,6,23,0.6)}
    .grid{display:grid;grid-template-columns:1fr 320px;gap:18px}
    .list{max-height:520px;overflow:auto}
    .disease{padding:12px;border-radius:8px;background:var(--glass);margin-bottom:10px}
    .disease h3{margin:0;font-size:16px}
    .muted{color:var(--muted);font-size:13px}
    .btn{display:inline-block;padding:8px 12px;border-radius:8px;background:linear-gradient(90deg,var(--accent),#60a5fa);color:#04263a;text-decoration:none;font-weight:600}
    input[type=text]{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}
    .small{font-size:13px}
    footer{margin-top:20px;color:var(--muted);font-size:13px}
    .pill{display:inline-block;padding:6px 8px;border-radius:999px;background:rgba(255,255,255,0.03);font-size:12px;margin-right:6px}
    /* responsive */
    @media(max-width:880px){.grid{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>Doenças & Benefícios</h1>
        <p class="lead">Guia rápido — informações gerais e lista de doenças com possíveis benefícios relacionados.</p>
      </div>
      <div>
        <span class="pill">Versão demo</span>
      </div>
    </header><div class="grid">
  <main class="card">
    <section>
      <h2>O que significa "benefícios"?</h2>
      <p class="muted small">"Benefícios" pode ter diferentes sentidos. Aqui temos dois enfoques — escolha qual você quer explorar:</p>
      <div style="margin-top:8px">
        <button class="btn" onclick="setView('saude')">Benefícios para saúde (tratamentos, qualidade de vida)</button>
        <button class="btn" style="margin-left:8px" onclick="setView('social')">Benefícios sociais / financeiros (auxílios, isenções)</button>
      </div>
      <p class="muted" style="margin-top:10px">Observação: este site é um template informativo. Para informações legais ou valores, consulte órgãos oficiais do seu país.</p>
    </section>

    <section style="margin-top:16px">
      <h2 id="viewTitle">Explorando benefícios para saúde</h2>
      <p class="muted">Selecione uma doença na lista à direita para ver detalhes e ideias de benefícios possíveis.</p>

      <div id="detail" class="card" style="margin-top:12px;background:rgba(255,255,255,0.02)">
        <h3 id="dTitle">Selecione uma doença</h3>
        <p id="dDesc" class="muted">Clique em qualquer item da lista para ver descrição, possíveis impactos na vida diária e exemplos de benefícios que podem estar associados.</p>
        <div style="margin-top:10px">
          <strong>Exemplos de benefícios (genéricos):</strong>
          <ul class="muted small">
            <li>Acesso prioritário ou gratuito a tratamentos e medicamentos</li>
            <li>Programas de reabilitação e fisioterapia</li>
            <li>Orientação nutricional e suporte psicossocial</li>
            <li>Em alguns países: auxílio-financeiro, isenção fiscal ou direito a aposentadoria por invalidez (verifique localmente)</li>
          </ul>
        </div>
      </div>
    </section>

    <section style="margin-top:16px">
      <h2>Recursos</h2>
      <p class="muted small">Quer transformar em um site real com banco de dados, cadastro de usuários ou traduzir pro seu país? Posso adaptar este template para:</p>
      <ul class="muted small">
        <li>Inserir benefícios específicos por país (ex.: regras do INSS no Brasil)</li>
        <li>Transformar em WordPress, React ou página estática com deploy automático</li>
        <li>Adicionar formulário de contato e área administrativa</li>
      </ul>
    </section>
  </main>

  <aside class="card">
    <div style="margin-bottom:10px">
      <input id="search" type="text" placeholder="Buscar doença (ex.: Diabetes, Câncer)" oninput="filterList()" />
    </div>

    <div class="list" id="diseasesList">
      <!-- lista gerada por JS -->
    </div>

    <div style="margin-top:12px">
      <a class="btn" href="#" onclick="downloadDemo()">Baixar resumo (demo)</a>
    </div>
  </aside>
</div>

<footer>
  <p>Disclaimer: conteúdo de exemplo. Não substitui orientação médica ou jurídica. Atualize as seções de "benefícios sociais" com legislação local antes de publicar.</p>
</footer>

  </div>  <script>
    const diseases = [
      {id:'diabetes', name:'Diabetes', desc:'Doença crônica que afeta a forma como o corpo processa glicose. Requer acompanhamento médico, medicação e mudanças de estilo de vida.', healthBenefits:['Acesso a programas de educação em diabetes','Fornecimento subsidiado de insulina e testes em alguns sistemas de saúde','Acompanhamento multidisciplinar (nutrição, endocrinologia)'], socialBenefits:['Auxílio-doença em casos de incapacidade temporária (depende da legislação local)','Possíveis isenções fiscais para medicamentos em algumas regiões']},
      {id:'cancer', name:'Câncer', desc:'Conjunto de doenças caracterizadas por crescimento celular descontrolado. O tratamento varia conforme tipo e estágio.', healthBenefits:['Tratamentos específicos (quimioterapia, radioterapia, cirurgia)','Acesso a centros de referência e grupos de apoio','Programas de reabilitação pós-tratamento'], socialBenefits:['Apoio financeiro por incapacidade temporária ou aposentadoria por invalidez (varia por país)','Programas de suporte social']},
      {id:'asma', name:'Asma', desc:'Doença inflamatória crônica das vias aéreas que causa episódios de falta de ar e chiado.', healthBenefits:['Plano de manejo e medicamentos controladores','Educação para prevenir crises','Acesso rápido a atendimento de emergência quando necessário'], socialBenefits:['Em alguns locais, direito a adaptações no trabalho/escola']},
      {id:'depressao', name:'Depressão', desc:'Transtorno mental que afeta o humor, o pensamento e o comportamento, com impacto significativo na qualidade de vida.', healthBenefits:['Terapia psicológica e, quando indicado, tratamento farmacológico','Programas de apoio e reinserção no trabalho'], socialBenefits:['Auxílios por incapacidade temporária em casos severos; políticas de licença médica variam']}
    ];

    let currentView = 'saude';
    const listEl = document.getElementById('diseasesList');
    const dTitle = document.getElementById('dTitle');
    const dDesc = document.getElementById('dDesc');
    const viewTitle = document.getElementById('viewTitle');

    function renderList(items){
      listEl.innerHTML = '';
      items.forEach(d=>{
        const div = document.createElement('div'); div.className='disease';
        div.innerHTML = `<h3>${d.name}</h3><p class='muted small'>${d.desc.substring(0,100)}...</p><div style='margin-top:8px'><a href='#' class='small' onclick="showDetail('${d.id}');return false">Ver detalhes</a></div>`;
        listEl.appendChild(div);
      })
    }

    function showDetail(id){
      const d = diseases.find(x=>x.id===id);
      if(!d) return;
      dTitle.textContent = d.name;
      const benefits = currentView === 'saude' ? d.healthBenefits : d.socialBenefits;
      dDesc.innerHTML = `<p class='muted'>${d.desc}</p><strong>Possíveis benefícios (${currentView === 'saude' ? 'saúde' : 'sociais'}):</strong><ul class='muted small'>${benefits.map(b=>`<li>${b}</li>`).join('')}</ul>`;
    }

    function setView(v){
      currentView = v;
      viewTitle.textContent = v === 'saude' ? 'Explorando benefícios para saúde' : 'Explorando benefícios sociais / financeiros';
      // reset detail
      dTitle.textContent = 'Selecione uma doença';
      dDesc.textContent = 'Clique em qualquer item da lista para ver descrição, possíveis impactos na vida diária e exemplos de benefícios que podem estar associados.';
    }

    function filterList(){
      const q = document.getElementById('search').value.toLowerCase();
      renderList(diseases.filter(d=>d.name.toLowerCase().includes(q) || d.desc.toLowerCase().includes(q)));
    }

    function downloadDemo(){
      const text = 'Resumo - Doenças & Benefícios\n\n' + diseases.map(d=>`${d.name} - ${d.desc}\nBenefícios (saúde): ${d.healthBenefits.join('; ')}\nBenefícios (sociais): ${d.socialBenefits.join('; ')}\n\n`).join('\n');
      const blob = new Blob([text],{type:'text/plain'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = 'resumo_doencas_beneficios.txt'; a.click(); URL.revokeObjectURL(url);
    }

    // initial
    renderList(diseases);
  </script></body>
</html>
