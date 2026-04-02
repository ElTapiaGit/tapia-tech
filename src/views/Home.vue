<template>
  <main class="flex flex-col items-center justify-center min-h-screen bg-slate-50 p-6 text-center">
    <div class="max-w-2xl w-full">
      <img src="/logo-2.png" alt="Tapia Tech" class="w-24 mx-auto mb-6" />
      <h1 class="text-4xl font-extrabold text-slate-900 tracking-tight">Software Solutions Tapia Tech</h1>
      <p class="text-slate-500 mt-3 text-lg">Desarrollo de ecosistemas SaaS y soluciones digitales avanzadas.</p>
      <p class="text-slate-400 text-sm italic">Cochabamba, Bolivia</p>
      
      <div class="mt-12 text-left">
        <h2 class="text-sm font-bold uppercase tracking-widest text-slate-400 mb-4 px-2">Proyectos Destacados</h2>
        <div class="p-6 border border-slate-200 rounded-2xl bg-white shadow-sm hover:shadow-md transition-shadow">
          <div class="flex items-center gap-4 mb-3">
            <div class="size-10 bg-blue-600 rounded-lg flex items-center justify-center text-white font-bold">RK</div>
            <h3 class="font-bold text-xl">Reservas Kordya</h3>
          </div>
          <p class="text-slate-600 leading-relaxed">
            SaaS especializado en la automatización de citas y control de acceso mediante tickets QR dinámicos. Optimizado para la escala comercial y gestión en tiempo real.
          </p>
        </div>
      </div>

      <div class="mt-10 p-6 bg-slate-100 rounded-2xl border border-slate-200">
        <h3 class="font-bold text-slate-800 mb-2">Centro de Soporte</h3>
        <p class="text-sm text-slate-500">¿Necesitas ayuda con nuestras plataformas?</p>
        <a href="mailto:soporte.user.app@gmail.com" class="text-blue-600 font-medium text-sm hover:underline">soporte.user.app@gmail.com</a>
      </div>
    </div>

    <footer class="mt-16 flex flex-wrap justify-center gap-x-8 gap-y-4 text-xs font-bold text-slate-400 uppercase tracking-widest">
      <router-link to="/privacy" class="hover:text-blue-600 transition-colors">Política de Privacidad</router-link>
      <router-link to="/terms" class="hover:text-blue-600 transition-colors">Términos de Servicio</router-link>
      <span>© 2026 Tapia Tech</span>
    </footer>
  </main>
</template>