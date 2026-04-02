<template>
  <div class="max-w-4xl mx-auto p-10 text-slate-800 leading-relaxed">
    <router-link to="/" class="text-blue-600 font-bold text-sm mb-10 inline-block">← INICIO</router-link>
    <h1 class="text-4xl font-bold mb-4">Política de Privacidad</h1>
    <p class="text-slate-400 mb-10">Última actualización: 01 de Abril de 2026</p>

    <div class="space-y-10">
      <section>
        <h2 class="text-2xl font-bold mb-4 border-b pb-2">1. Tratamiento de Datos</h2>
        <p><strong>Tapia Tech</strong> actúa como encargado del tratamiento de datos para el software <strong>Reservas Kordya</strong>. Nos comprometemos a garantizar la confidencialidad y seguridad de la información personal de nuestros usuarios bajo estándares internacionales de protección de datos.</p>
      </section>

      <section>
        <h2 class="text-2xl font-bold mb-4 border-b pb-2">2. Información Recopilada</h2>
        <ul class="list-disc ml-6 space-y-3">
          <li><strong>Datos de Identificación:</strong> Nombres y correos electrónicos procesados exclusivamente para la autenticación de cuenta mediante <strong>Supabase Auth</strong>.</li>
          <li><strong>Datos Técnicos:</strong> Identificadores de dispositivo y tokens de <strong>Firebase Cloud Messaging (FCM)</strong> para la entrega de alertas operativas.</li>
          <li><strong>Analítica:</strong> Recopilación de métricas de rendimiento y errores mediante Google Play Console para la mejora continua del servicio.</li>
        </ul>
      </section>

      <section>
        <h2 class="text-2xl font-bold mb-4 border-b pb-2">3. Almacenamiento y Seguridad</h2>
        <p>Utilizamos infraestructura de nivel empresarial en la nube. La información se almacena en bases de datos PostgreSQL cifradas (Supabase) y no se utilizan cookies de seguimiento publicitario, limitando el almacenamiento local a <strong>LocalStorage</strong> para la persistencia técnica de la sesión.</p>
      </section>

      <section class="p-6 bg-red-50 rounded-xl border border-red-100">
        <h2 class="text-xl font-bold text-red-800 mb-3">4. Derechos del Usuario y Eliminación</h2>
        <p class="text-sm text-red-700">
          Usted tiene derecho a solicitar la eliminación definitiva de su cuenta y todos los datos asociados. Para ejercer este derecho, debe enviar una solicitud formal a <strong>soporte.user.app@gmail.com</strong>. Las solicitudes de baja se procesan en un periodo no mayor a 7 días hábiles.
        </p>
      </section>
    </div>
  </div>
</template>