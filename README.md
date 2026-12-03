# Calculadora-media-final-
Para calcular a media de entrada na faculdade 
<html lang="pt-pt">
    <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cálculo da Média do Secundário</title>
    <!-- URLs atualizadas para a versão estável mais recente do PyScript -->
    <link rel="stylesheet" href="https://pyscript.net/releases/2026.7.3/core.css" />
    <script type="module" src="https://pyscript.net/releases/2026.7.3/core.js"></script>

    
  <style>
        body { font-family: Arial, sans-serif; background-color: #6a6ac7; margin: 20px; color: #333; }
        .container { max-width: 600px; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 0 10px rgba(0,0,0,0.1); margin: 0 auto; }
        h1, h3 { color: #0056b3; }
        .seccao { border-left: 4px solid #0056b3; padding-left: 10px; margin-bottom: 20px; background: #fafafa; padding-top: 5px; padding-bottom: 5px; }
        label { display: block; margin: 8px 0 4px; font-weight: bold; }
        input[type="number"], select { width: 100%; padding: 8px; box-sizing: border-box; border: 1px solid #ccc; border-radius: 4px; }
        button { background-color: #100dbe; color: white; border: none; padding: 15px 20px; font-size: 16px; border-radius: 4px; cursor: pointer; width: 100%; margin-top: 20px; font-weight: bold; }
        button:hover { background-color: #100dbe; }
        #resultado { margin-top: 20px; padding: 15px; background: #e2f0d9; border-left: 4px solid #385723; font-size: 18px; font-weight: bold; display: none; }
        .btn-limpar { background-color: #a11f1f; color: white; border: none; padding: 15px 20px; font-size: 16px; border-radius: 4px; cursor: pointer; width: 100%; margin-top: 10px; font-weight: bold; }
        .btn-limpar:hover { background-color: #a11f1f; }
        #resultado  { margin-top: 20px; padding: 15px; background: #e2f0d9; }
    
    </style>

</head>
<body>

<div class="container">
    <h1>Cálculo da Média do Secundário</h1>
    <p>Insira as suas notas (0 a 20). Use pontos para as casas decimais (ex: 13.5).</p>
    <!-- PORTUGUÊS -->
    <div class="seccao">
        <h3>Português</h3>
        <label>Nota 10º Ano:</label> <input type="number" id="port_10" step="0.1" value="10" min="0" max="20" value="10">
        <label>Nota 11º Ano:</label> <input type="number" id="port_11" step="0.1" value="10" min="0" max="20" value="10">
        <label>Nota 12º Ano:</label> <input type="number" id="port_12" step="0.1" value="10" min="0" max="20" value="10">
        <label>Nota Exame:</label> <input type="number" id="port_exame" step="0.1" value="10" min="0" max="20" value="10">
    </div>
<!-- EDUCAÇÃO FÍSICA -->
    <div class="seccao">
        <h3>Educação Física</h3>
        <label>Nota 10º Ano:</label> <input type="number" id="edf_10" step="0.1" value="10" min="0" max="20" value="10">
        <label>Nota 11º Ano:</label> <input type="number" id="edf_11" step="0.1" value="10" min="0" max="20" value="10">
        <label>Nota 12º Ano:</label> <input type="number" id="edf_12" step="0.1" value="10" min="0" max="20" value="10">
    </div>
<!-- DECISÃO BIANUAIS -->
    <div class="seccao">
        <h3>Configuração de Exames</h3>
        <label>O exame de 2 disciplinas bianuais vão contar para a média interna?</label>
        <select id="decisao">
            <option value="sim">Sim</option>
            <option value="nao">Não</option>
        </select>
    </div>
<!-- OUTRAS DISCIPLINAS -->
    <div class="seccao">
        <h3>Disciplina Trienal (3 Anos)</h3>
        <label>Nota 10º Ano:</label> <input type="number" id="tri_10" step="0.1" value="10" min="0" max="20" value="10">
        <label>Nota 11º Ano:</label> <input type="number" id="tri_11" step="0.1" value="10" min="0" max="20" value="10">
        <label>Nota 12º Ano:</label> <input type="number" id="tri_12" step="0.1" value="10" min="0" max="20" value="10">
        <label>Nota Exame (Se aplicável / Usado se responder 'Não' acima):</label> <input type="number" id="tri_exame" step="0.1" value="10" min="0" max="20" value="10">
    </div>

  <div class="seccao">
        <h3>Disciplinas Bianuais (2 Anos)</h3>
        <label>Bianual 1 - Nota 10º:</label> <input type="number" id="b1_10" step="0.1" value="10" min="0" max="20" value="10">
        <label>Bianual 1 - Nota 11º:</label> <input type="number" id="b1_11" step="0.1" value="10" min="0" max="20" value="10">
        <label>Bianual 1 - Nota Exame:</label> <input type="number" id="b1_exame" step="0.1" value="10" min="0" max="20" value="10">
        
  <hr>
        <label>Bianual 2 - Nota 10º:</label> <input type="number" id="b2_10" step="0.1" value="10" min="0" max="20" value="10">
        <label>Bianual 2 - Nota 11º:</label> <input type="number" id="b2_11" step="0.1" value="10" min="0" max="20" value="10">
        <label>Bianual 2 - Nota Exame (Se aplicável):</label> <input type="number" id="b2_exame" step="0.1" value="10" min="0" max="20" value="10">

   <hr>
        <label>Bianual 3 - Nota 10º:</label> <input type="number" id="b3_10" step="0.1" value="10" min="0" max="20" value="10">
        <label>Bianual 3 - Nota 11º:</label> <input type="number" id="b3_11" step="0.1" value="10" min="0" max="20" value="10">

   <hr>
        <label>Bianual 4 - Nota 10º:</label> <input type="number" id="b4_10" step="0.1" value="10" min="0" max="20" value="10">
        <label>Bianual 4 - Nota 11º:</label> <input type="number" id="b4_11" step="0.1" value="10" min="0" max="20" value="10">
    </div>

  <div class="seccao">
        <h3>Disciplinas Anuais (12º Ano)</h3>
        <label>Disciplina Anual 1:</label> <input type="number" id="anual_1" step="0.1" value="10" min="0" max="20" value="10">
        <label>Disciplina Anual 2:</label> <input type="number" id="anual_2" step="0.1" value="10" min="0" max="20" value="10">
    </div>

  <div class="seccao">
        <h3>Provas de Ingresso</h3>
        <label>Vai usar os exames como Provas de Ingresso? (Se Sim, calcula automaticamente baseado nas regras do seu código):</label>
        <select id="provas_ingresso">
            <option value="sim">Sim</option>
            <option value="nao">Não</option>
        </select>
    </div>
    <!-- O botão agora usa um ID padrão para que o Python o detete diretamente -->
    <button id="btn-calcular">Calcular Média Final</button>
    <button id="btn-limpar" class="btn-limpar">Limpar Dados e Restaurar Padrão</button>
    <div id="resultado"></div>

</div>

<script>
  // 1. Guardar e recuperar números
  document.querySelectorAll('input[type="number"]').forEach(campo => {
    if (!campo.id) return;
    const guardado = localStorage.getItem(campo.id);
    if (guardado !== null) {
      campo.value = guardado;
    }
    campo.addEventListener("input", () => {
      localStorage.setItem(campo.id, campo.value);
    });
  });

  // 2. Guardar e recuperar seleções (Sim/Não)
  document.querySelectorAll('select').forEach(menu => {
    if (!menu.id) return;
    const guardado = localStorage.getItem(menu.id);
    if (guardado !== null) {
      menu.value = guardado;
    }
    menu.addEventListener("change", () => {
      localStorage.setItem(menu.id, menu.value);
    });
  });

  // 3. Dar finalidade ao botão de limpar
  const btnLimpar = document.getElementById("btn-limpar");
  if (btnLimpar) {
    btnLimpar.addEventListener("click", (e) => {
      e.preventDefault(); // Evita comportamentos inesperados caso esteja dentro de um form
      localStorage.clear();
      
      document.querySelectorAll('input[type="number"]').forEach(input => {
        input.value = "10";
      });
      
      document.querySelectorAll('select').forEach(select => {
        select.value = "sim";
      });
      
      const divResultado = document.getElementById("resultado");
      if (divResultado) {
        divResultado.style.display = "none";
      }
    });
  }
</script>


<script type="py">
from pyscript import document
from pyodide.ffi import create_proxy

def calcular_media(event):
    div_resultado = document.getElementById("resultado")
    div_resultado.style.display = "block"
    
    try:
        # 1. Recolher e converter dados do HTML
        a = float(document.getElementById("port_10").value)
        b = float(document.getElementById("port_11").value)
        c = float(document.getElementById("port_12").value)
        exame_portugues = float(document.getElementById("port_exame").value)
        
        h = float(document.getElementById("edf_10").value)
        i = float(document.getElementById("edf_11").value)
        j = float(document.getElementById("edf_12").value)
        
        decisao = document.getElementById("decisao").value
        
        d = float(document.getElementById("tri_10").value)
        f = float(document.getElementById("tri_11").value)
        g = float(document.getElementById("tri_12").value)
        exame_dois = float(document.getElementById("tri_exame").value)
        
        k = float(document.getElementById("b1_10").value)
        l = float(document.getElementById("b1_11").value)
        exame_tres = float(document.getElementById("b1_exame").value)
        
        m = float(document.getElementById("b2_10").value)
        n = float(document.getElementById("b2_11").value)
        exame_quatro = float(document.getElementById("b2_exame").value)
        
        o = float(document.getElementById("b3_10").value)
        p = float(document.getElementById("b3_11").value)
        
        q = float(document.getElementById("b4_10").value)
        r = float(document.getElementById("b4_11").value)
        
        s = float(document.getElementById("anual_1").value)
        t = float(document.getElementById("anual_2").value)
        
        u = document.getElementById("provas_ingresso").value
        
        # 2. Executar a lógica exata do seu ficheiro original
        media_portugues_disciplina = (a + b + c) / 3
        media_portugues = media_portugues_disciplina * 0.75 + exame_portugues * 0.25
        media_edf = (h + i + j) / 3
        
        if decisao == "sim":
            media_trianual_ = (d + f + g) / 3
            media_bianual_p = (k + l) / 2 * 0.75 + (exame_tres * 0.25)
            media_bianual_s = (m + n) / 2 * 0.75 + (0.25 * exame_quatro)
            media_bianual_t = (o + p) / 2
            media_bianual_q = (q + r) / 2
            
            if u == "sim":
                media_exames = (exame_tres + exame_quatro) / 2
            else:
                media_exames = (exame_tres + exame_portugues) / 2
        else:
            media_trianual_ = (d + f + g) / 3
            media_bianual_p = (k + l) / 2 * 0.75 + (exame_tres * 0.25)
            media_bianual_s = (m + n) / 2
            media_bianual_t = (o + p) / 2
            media_bianual_q = (q + r) / 2
            
            if u == "sim":
                media_exames = (exame_portugues + exame_dois) / 2
            else:
                media_exames = (exame_portugues + exame_tres) / 2

        media_interna = (media_portugues + media_edf + media_trianual_ + media_bianual_p + media_bianual_s + media_bianual_t + media_bianual_q + s + t) / 9
        media_final = (media_interna) * 0.5 + media_exames * 0.5
        
        # 3. Mostrar o resultado final
        div_resultado.style.backgroundColor = "#e2f0d9"
        div_resultado.style.borderColor = "#385723"
        div_resultado.innerHTML = f"MÉDIA DE INGRESSO: {media_final:.2f}"
        
    except Exception as err:
        # Se houver algum erro de digitação, mostra o erro exato no ecrã para sabermos o que falhou
        div_resultado.style.backgroundColor = "#fce4d6"
        div_resultado.style.borderColor = "#c65911"
        div_resultado.innerHTML = f"Erro no cálculo: {str(err)}. Verifique se todas as caixas têm números válidos."

# Vincula a função ao clique do botão usando um Listener nativo
botao = document.getElementById("btn-calcular")
botao.addEventListener("click", create_proxy(calcular_media))
</script>

</body>


</html>           
