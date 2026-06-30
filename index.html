<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tax Note Calc</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background-color: #f1f5f9; padding-bottom: 70px; color: #1e293b; }
        
        /* Cabeçalho */
        header { background-color: #2563eb; color: white; padding: 15px; text-align: center; font-size: 20px; font-weight: bold; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
        
        /* Contentor de Páginas */
        .page { display: none; padding: 15px; max-width: 600px; margin: 0 auto; }
        .page.active { display: block; }

        /* Cartões e Blocos */
        .card { background: white; padding: 15px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.05); margin-bottom: 12px; }
        .dashboard { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 15px; }
        .dash-tile { background: white; padding: 12px; border-radius: 8px; text-align: center; box-shadow: 0 2px 4px rgba(0,0,0,0.05); }
        .dash-tile h4 { font-size: 12px; color: #64748b; text-transform: uppercase; }
        .dash-tile p { font-size: 16px; font-weight: bold; margin-top: 5px; }

        /* Formulários */
        .form-group { margin-bottom: 12px; }
        .form-group label { display: block; font-size: 13px; font-weight: bold; margin-bottom: 4px; color: #475569; }
        .form-group input, .form-group textarea { width: 100%; padding: 10px; border: 1px solid #cbd5e1; border-radius: 6px; font-size: 14px; }
        
        /* Botões */
        .btn { background-color: #2563eb; color: white; border: none; padding: 12px; width: 100%; border-radius: 6px; font-weight: bold; font-size: 14px; cursor: pointer; transition: 0.2s; }
        .btn:hover { background-color: #1d4ed8; }
        .btn-success { background-color: #16a34a; }
        .btn-success:hover { background-color: #15803d; }
        .btn-wa { background-color: #25d366; margin-top: 8px; }

        /* Listas */
        .item-lista { display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #f1f5f9; padding: 10px 0; }
        .item-lista:last-child { border: none; }
        .item-info .title { font-weight: bold; font-size: 15px; }
        .item-info .subtitle { font-size: 12px; color: #64748b; margin-top: 2px; }
        .item-values { text-align: right; }
        .val-bruto { font-weight: bold; font-size: 14px; }
        .val-imposto { font-size: 12px; color: #dc2626; font-weight: 500; }
        .val-entrada { color: #16a34a; font-weight: bold; }
        .val-saida { color: #dc2626; font-weight: bold; }

        /* Menu Inferior */
        nav { position: fixed; bottom: 0; left: 0; right: 0; background: white; display: flex; justify-content: space-around; border-top: 1px solid #e2e8f0; box-shadow: 0 -2px 10px rgba(0,0,0,0.05); }
        nav button { background: none; border: none; padding: 12px; color: #64748b; display: flex; flex-direction: column; align-items: center; gap: 4px; cursor: pointer; width: 33%; font-size: 11px; }
        nav button.active { color: #2563eb; font-weight: bold; }
        nav button i { font-size: 20px; }
    </style>
</head>
<body>

    <header id="header-title">Histórico de Notas</header>

    <div id="page-notas" class="page active">
        <div class="dashboard">
            <div class="dash-tile">
                <h4>Faturamento Bruto</h4>
                <p id="dash-faturamento">R$ 0,00</p>
            </div>
            <div class="dash-tile">
                <h4>Total Impostos</h4>
                <p id="dash-imposto" style="color: #dc2626;">R$ 0,00</p>
            </div>
        </div>

        <div class="card">
            <h3 style="margin-bottom: 10px; font-size: 16px;">Nova Apuração / Simulador</h3>
            <div class="form-group">
                <label>Nome do Cliente</label>
                <input type="text" id="nota-cliente" placeholder="Ex: Pousada ou Empresa X">
            </div>
            <div class="form-group">
                <label>Número da Nota</label>
                <input type="number" id="nota-numero" placeholder="Ex: 101">
            </div>
            <div class="form-group">
                <label>Valor Bruto (R$)</label>
                <input type="number" id="nota-valor" placeholder="0.00" oninput="calcularPrevia()">
            </div>
            <div class="form-group">
                <label>Alíquota do Imposto (%)</label>
                <input type="number" id="nota-aliquota" placeholder="Ex: 6" oninput="calcularPrevia()">
            </div>
            <div id="previa-imposto" style="margin: 10px 0; font-size: 13px; font-weight: bold; color: #e67e22; display: none;">
                Custo do Imposto: R$ 0,00 | Líquido: R$ 0,00
            </div>
            <button class="btn btn-success" onclick="salvarNota()">Salvar Nota no Histórico</button>
        </div>

        <div class="card">
            <h3 style="margin-bottom: 10px; font-size: 16px;">Notas Lançadas (Ordem Cronológica/Número)</h3>
            <div id="lista-notas"></div>
        </div>
    </div>

    <div id="page-modelos" class="page">
        <div class="card">
            <h3 style="margin-bottom: 10px; font-size: 16px;">Criar Rascunho para Contabilidade</h3>
            <div class="form-group">
                <label>Título do Modelo</label>
                <input type="text" id="mod-titulo" placeholder="Ex: Pintura Recorrente">
            </div>
            <div class="form-group">
                <label>Nome do Cliente/Tomador</label>
                <input type="text" id="mod-cliente" placeholder="Razão Social ou Nome">
            </div>
            <div class="form-group">
                <label>Descrição Detalhada do Serviço</label>
                <textarea id="mod-descricao" rows="3" placeholder="Descreva o serviço executado..."></textarea>
            </div>
            <div class="form-group">
                <label>Valor Estimado (R$)</label>
                <input type="number" id="mod-valor" placeholder="0.00">
            </div>
            <button class="btn" onclick="salvarModelo()">Guardar Modelo</button>
        </div>

        <div id="lista-modelos"></div>
    </div>

    <div id="page-financeiro" class="page">
        <div class="dashboard">
            <div class="dash-tile">
                <h4>Saldo em Caixa</h4>
                <p id="fin-saldo" style="color: #16a34a;">R$ 0,00</p>
            </div>
            <div class="dash-tile">
                <h4>Despesas Lançadas</h4>
                <p id="fin-despesas" style="color: #dc2626;">R$ 0,00</p>
            </div>
        </div>

        <div class="card">
            <h3 style="margin-bottom: 10px; font-size: 16px;">Lançar Despesa (Saída de Caixa)</h3>
            <div class="form-group">
                <label>Descrição do Gasto</label>
                <input type="text" id="fin-desc" placeholder="Ex: Compra de tintas, Ajudantes...">
            </div>
            <div class="form-group">
                <label>Valor da Despesa (R$)</label>
                <input type="number" id="fin-valor" placeholder="0.00">
            </div>
            <button class="btn btn-success" onclick="salvarDespesa()">Registar Despesa</button>
        </div>

        <div class="card">
            <h3 style="margin-bottom: 10px; font-size: 16px;">Extrato de Fluxo de Caixa</h3>
            <div id="lista-financeiro"></div>
        </div>
    </div>

    <nav>
        <button id="nav-notas" class="active" onclick="switchPage('notas', 'Histórico de Notas')">
            <i class="fa-solid fa-file-invoice-dollar"></i>Notas
        </button>
        <button id="nav-modelos" onclick="switchPage('modelos', 'Modelos de Notas')">
            <i class="fa-solid fa-copy"></i>Modelos
        </button>
        <button id="nav-financeiro" onclick="switchPage('financeiro', 'Gestão Financeira')">
            <i class="fa-solid fa-wallet"></i>Financeiro
        </button>
    </nav>

    <script>
        // Banco de dados local na memória do navegador (LocalStorage)
        let dbNotas = JSON.parse(localStorage.getItem('db_notas')) || [];
        let dbModelos = JSON.parse(localStorage.getItem('db_modelos')) || [];
        let dbFinanceiro = JSON.parse(localStorage.getItem('db_financeiro')) || [];

        // Alternar entre as abas
        function switchPage(pageId, title) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.querySelectorAll('nav button').forEach(b => b.classList.remove('active'));
            
            document.getElementById('page-' + pageId).classList.add('active');
            document.getElementById('nav-' + pageId).classList.add('active');
            document.getElementById('header-title').innerText = title;
            renderAll();
        }

        // Cálculo em Tempo Real
        function calcularPrevia() {
            let valor = parseFloat(document.getElementById('nota-valor').value) || 0;
            let aliquota = parseFloat(document.getElementById('nota-aliquota').value) || 0;
            let divPrevia = document.getElementById('previa-imposto');

            if (valor > 0 && aliquota >= 0) {
                let imposto = (valor * aliquota) / 100;
                let liquido = valor - imposto;
                divPrevia.style.display = "block";
                divPrevia.innerText = `Custo do Imposto: R$ ${imposto.toFixed(2)} | Líquido: R$ ${liquido.toFixed(2)}`;
            } else {
                divPrevia.style.display = "none";
            }
        }

        // Salvar Nota e gerar Entrada Automática no Financeiro
        function salvarNota() {
            let cliente = document.getElementById('nota-cliente').value;
            let numero = parseInt(document.getElementById('nota-numero').value);
            let valor = parseFloat(document.getElementById('nota-valor').value);
            let aliquota = parseFloat(document.getElementById('nota-aliquota').value);

            if(!cliente || !numero || !valor || isNaN(aliquota)) return alert("Preencha todos os campos corretamente.");

            let imposto = (valor * aliquota) / 100;
            let novaNota = { cliente, numero, valor, aliquota, imposto, data: new Date().toISOString().split('T')[0] };
            
            dbNotas.push(novaNota);
            
            // Entrada automática no financeiro
            dbFinanceiro.push({ tipo: 'ENTRADA', descricao: `Recebimento Nota #${numero} - ${cliente}`, valor: valor, data: novaNota.data });

            localStorage.setItem('db_notas', JSON.stringify(dbNotas));
            localStorage.setItem('db_financeiro', JSON.stringify(dbFinanceiro));
            
            // Limpar campos
            document.getElementById('nota-cliente').value = '';
            document.getElementById('nota-numero').value = '';
            document.getElementById('nota-valor').value = '';
            document.getElementById('nota-aliquota').value = '';
            document.getElementById('previa-imposto').style.display = "none";

            renderAll();
            alert("Nota guardada e lançada no financeiro!");
        }

        // Salvar Modelo de Rascunho
        function salvarModelo() {
            let titulo = document.getElementById('mod-titulo').value;
            let cliente = document.getElementById('mod-cliente').value;
            let descricao = document.getElementById('mod-descricao').value;
            let valor = parseFloat(document.getElementById('mod-valor').value) || 0;

            if(!titulo) return alert("Insira um título para o modelo.");

            dbModelos.push({ titulo, cliente, descricao, valor });
            localStorage.setItem('db_modelos', JSON.stringify(dbModelos));

            document.getElementById('mod-titulo').value = '';
            document.getElementById('mod-cliente').value = '';
            document.getElementById('mod-descricao').value = '';
            document.getElementById('mod-valor').value = '';

            renderAll();
        }

        // Salvar Despesa Manual
        function salvarDespesa() {
            let descricao = document.getElementById('fin-desc').value;
            let valor = parseFloat(document.getElementById('fin-valor').value);

            if(!descricao || !valor) return alert("Preencha os dados da despesa.");

            dbFinanceiro.push({ tipo: 'SAÍDA', descricao, valor, data: new Date().toISOString().split('T')[0] });
            localStorage.setItem('db_financeiro', JSON.stringify(dbFinanceiro));

            document.getElementById('fin-desc').value = '';
            document.getElementById('fin-valor').value = '';

            renderAll();
        }

        // Enviar rascunho via WhatsApp para Contabilidade
        function enviarWhatsApp(index) {
            let m = dbModelos[index];
            let texto = `*Solicitação de Emissão de Nota Fiscal*\n\n*Cliente:* ${m.cliente || 'Não informado'}\n*Serviço:* ${m.descricao || 'Não informado'}\n*Valor Estimado:* R$ ${m.valor.toFixed(2)}`;
            window.open(`https://api.whatsapp.com/send?text=${encodeURIComponent(texto)}`, '_blank');
        }

        // Atualizar listagens e painéis
        function renderAll() {
            // Regra de Negócio: Ordenar Notas por Data e Número (Decrescente)
            dbNotas.sort((a,b) => b.data.localeCompare(a.data) || b.numero - a.numero);

            // Renderizar Notas e Dashboard Fiscal
            let totalFaturamento = 0;
            let totalImpostos = 0;
            let htmlNotas = '';
            
            dbNotas.forEach(n => {
                totalFaturamento += n.valor;
                totalImpostos += n.imposto;
                htmlNotas += `
                    <div class="item-lista">
                        <div class="item-info">
                            <div class="title">#${n.numero} - ${n.cliente}</div>
                            <div class="subtitle">Emissão: ${n.data.split('-').reverse().join('/')} | Alíquota: ${n.aliquota}%</div>
                        </div>
                        <div class="item-values">
                            <div class="val-bruto">R$ ${n.valor.toFixed(2)}</div>
                            <div class="val-imposto">Imp: R$ ${n.imposto.toFixed(2)}</div>
                        </div>
                    </div>`;
            });
            document.getElementById('dash-faturamento').innerText = `R$ ${totalFaturamento.toFixed(2)}`;
            document.getElementById('dash-imposto').innerText = `R$ ${totalImpostos.toFixed(2)}`;
            document.getElementById('lista-notas').innerHTML = htmlNotas || '<p style="font-size:13px; color:#64748b;">Nenhuma nota lançada.</p>';

            // Renderizar Modelos
            let htmlModelos = '';
            dbModelos.forEach((m, idx) => {
                htmlModelos += `
                    <div class="card">
                        <h4 style="color:#2563eb;">${m.titulo}</h4>
                        <p style="font-size:13px; margin: 5px 0;"><b>Cliente:</b> ${m.cliente}</p>
                        <p style="font-size:13px; color:#475569;"><b>Serviço:</b> ${m.descricao}</p>
                        <p style="font-size:14px; font-weight:bold; margin-top:5px;">Valor Base: R$ ${m.valor.toFixed(2)}</p>
                        <button class="btn btn-wa" onclick="enviarWhatsApp(${idx})"><i class="fa-brands fa-whatsapp"></i> Enviar p/ Contabilidade</button>
                    </div>`;
            });
            document.getElementById('lista-modelos').innerHTML = htmlModelos || '<p style="font-size:13px; color:#64748b;">Nenhum modelo guardado.</p>';

            // Renderizar Financeiro e Dashboard de Caixa
            let saldoCaixa = 0;
            let totalDespesas = 0;
            let htmlFin = '';

            dbFinanceiro.forEach(f => {
                if (f.tipo === 'ENTRADA') saldoCaixa += f.valor;
                if (f.tipo === 'SAÍDA') { saldoCaixa -= f.valor; totalDespesas += f.valor; }
                
                htmlFin += `
                    <div class="item-lista">
                        <div class="item-info">
                            <div class="title">${f.descricao}</div>
                            <div class="subtitle">${f.data.split('-').reverse().join('/')}</div>
                        </div>
                        <div class="item-values">
                            <span class="${f.tipo === 'ENTRADA' ? 'val-entrada' : 'val-saida'}">
                                ${f.tipo === 'ENTRADA' ? '+' : '-'} R$ ${f.valor.toFixed(2)}
                            </span>
                        </div>
                    </div>`;
            });
            document.getElementById('fin-saldo').innerText = `R$ ${saldoCaixa.toFixed(2)}`;
            document.getElementById('fin-saldo').style.color = saldoCaixa >= 0 ? '#16a34a' : '#dc2626';
            document.getElementById('fin-despesas').innerText = `R$ ${totalDespesas.toFixed(2)}`;
            document.getElementById('lista-financeiro').innerHTML = htmlFin || '<p style="font-size:13px; color:#64748b;">Sem movimentações.</p>';
        }

        // Inicializar aplicação
        renderAll();
    </script>
</body>
</html>
