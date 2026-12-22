## **TUTORIAL PARA DESARROLLADORES (PARCHE MÍNIMO)**

**# Declarar dependencia en plugin.yml:**
depend: [LowFireClayAPI]
_(Usá softdepend: [LowFireClayAPI] si tu plugin debe arrancar aunque ClayAPI no esté presente)._

# **Registrar el receptor en ClayReceiver.java:**
Usá LowFireClayAPI.get() para obtener el ClayBroker y llamá a broker.registerMailHandler("NombrePlugin", mail -> { ... }) para responder órdenes críticas (RESERVE_AND_CHARGE, REFUND, etc.) devolviendo "OK", "DENIED" o "UNKNOWN_ACTION". Para avisos rápidos, usá broker.registerPackageHandler("NombrePlugin", pkg -> { ... }).

# **Enviar mensajes desde ClaySender.java:**
Para Mail, armá un ClayMail.create(from, to, action, ClayPermission.ACTION, timeoutMs, Map.of("txId", txId, "player", player, "amount", amount, "reason", reason)) y envialo con api.getBroker().sendMail(mail).
Para Package, armá new ClayPackage(from, to, topic, Map.of(...)) y envialo con api.getBroker().sendPackage(pkg).

# **Conectar en onEnable():**
Si getServer().getPluginManager().getPlugin("LowFireClayAPI") != null, llamá a ClayReceiver.register().