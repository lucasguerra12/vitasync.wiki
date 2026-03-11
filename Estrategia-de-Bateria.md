<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Estratégia de Bateria</h1>
<p>← [[Sensores de Hardware]] | [[Modulo NutriLens]] →</p>
<hr>
<h2>Por que isso importa?</h2>
<p>O VitaSync usa <strong>6 sensores de hardware simultaneamente</strong>. Sem uma estratégia clara, o app pode consumir 20-30% da bateria por hora. O objetivo é manter o consumo abaixo de <strong>5% por hora</strong> em uso normal.</p>
<hr>
<h2>Regra Geral</h2>
<blockquote>
<p><strong>Sensor ligado = justificativa clara. Sensor desnecessário = desligado imediatamente.</strong></p>
</blockquote>
<hr>
<h2>Acelerômetro — Passos</h2>

Situação | Comportamento
-- | --
App aberto, tela ativa | Sensor ativo, atualiza a cada 30s
App em background | Headless JS mantém contagem ativa
Meia-noite | Salva total do dia no WatermelonDB, zera contador
App fechado pelo usuário | Headless JS continua até o usuário desativar nas configurações


<hr>
<p>← [[Sensores de Hardware]] | [[Modulo NutriLens]] →</p></body></html><!--EndFragment-->
</body>
</html>