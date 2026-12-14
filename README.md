# Medfundstudio
<!DOCTYPE html>
<html lang="id"><head><script>(function(){
function slug(s){
  try{return s.trim().toLowerCase().replace(/[^\p{L}\p{N}\s_-]/gu,'').replace(/\s+/g,'-');}
  catch(e){return s.trim().toLowerCase().replace(/[^a-z0-9\s_-]/g,'').replace(/\s+/g,'-');}
}
function findHashTarget(hash){
  if(!hash||hash==='#')return null;
  var raw=hash.charAt(0)==='#'?hash.slice(1):hash;
  var dec=raw;
  try{dec=decodeURIComponent(raw);}catch(e){}
  var el=document.getElementById(raw)||document.getElementById(dec);
  if(el)return el;
  try{
    if(typeof CSS!=='undefined'&&CSS.escape){
      el=document.querySelector('[name="'+CSS.escape(raw)+'"]')||
         document.querySelector('[name="'+CSS.escape(dec)+'"]');
    }else{
      var named=document.getElementsByName(raw);
      if(named&&named.length>0)return named[0];
    }
  }catch(e){}
  if(el)return el;
  var targetSlug=slug(dec);
  if(targetSlug){
    var headings=document.querySelectorAll('h1,h2,h3,h4,h5,h6');
    for(var i=0;i<headings.length;i++){
      if(slug(headings[i].textContent||'')===targetSlug)return headings[i];
    }
  }
  return null;
}
function getInPageHash(a,href){
  if(href.charAt(0)==='#')return href;
  try{
    var u=new URL(href,window.location.href);
    if(u.hash&&u.origin===window.location.origin&&u.pathname===window.location.pathname){
      return u.hash;
    }
  }catch(e){}
  return null;
}
function findAnchor(target){
  var el=target instanceof Element?target:(target&&target.parentElement?target.parentElement:null);
  return el&&typeof el.closest==='function'?el.closest('a'):null;
}
function configureAnchor(a){
  var href=a.getAttribute('href');
  if(!href||href.trim().toLowerCase().indexOf('javascript:')===0||a.hasAttribute('download'))return;
  if(getInPageHash(a,href)!==null)return;
  var t=a.getAttribute('target');
  if(!t||t.toLowerCase()!=='_blank'){a.setAttribute('target','_blank');}
  if(!a.getAttribute('rel')){a.setAttribute('rel','noopener noreferrer');}
}
function configureAllAnchors(){
  var anchors=document.querySelectorAll('a[href]');
  for(var i=0;i<anchors.length;i++){configureAnchor(anchors[i]);}
}
function postOpenLink(rawUrl){
  if(typeof rawUrl!=='string'||!rawUrl)return false;
  try{
    var u=new URL(rawUrl,document.baseURI);
    if(u.protocol!=='http:'&&u.protocol!=='https:')return false;
    window.parent.postMessage({'type':'robinCanvasOpenLink','url':u.href},'*');
    return true;
  }catch(e){return false;}
}
var nativeOpen=window.open;
window.open=function(url){
  if(url!==undefined&&url!==null&&postOpenLink(String(url)))return null;
  return nativeOpen.apply(window,arguments);
};
if(document.readyState==='loading'){
  document.addEventListener('DOMContentLoaded',configureAllAnchors,{once:true});
}else{
  configureAllAnchors();
}
document.addEventListener('click',function(event){
  var a=findAnchor(event.target);
  if(a)configureAnchor(a);
},{capture:true});
document.addEventListener('click',function(event){
  if(event.defaultPrevented)return;
  var a=findAnchor(event.target);
  if(!a)return;
  var href=a.getAttribute('href');
  if(!href||href.trim().toLowerCase().indexOf('javascript:')===0||a.hasAttribute('download'))return;
  var hash=getInPageHash(a,href);
  if(hash===null){
    if(postOpenLink(a.href))event.preventDefault();
    return;
  }
  event.preventDefault();
  if(hash==='#'){window.scrollTo({top:0,behavior:'smooth'});return;}
  var targetEl=findHashTarget(hash);
  if(targetEl){targetEl.scrollIntoView({behavior:'smooth',block:'start'});}
});
})();</script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MedFund Studio: Interactive Funding &amp; Deal Room</title>
  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Font Inter via Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet">

  <script>
    // Konfigurasi tema Tailwind untuk nuansa Fintech & Healthtech (Teal Medis, Slate Biru, Aksen Amber)
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
          },
          colors: {
            medteal: {
              50: '#f0fdfa',
              100: '#ccfbf1',
              200: '#99f6e4',
              600: '#0d9488',
              700: '#0f766e',
              800: '#115e59',
            },
            medamber: {
              50: '#fffbeb',
              100: '#fef3c7',
              500: '#f59e0b',
              600: '#d97706',
              700: '#b45309',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* Angka sejajar agar tidak bergeser saat slider digerakkan */
    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    /* Styling kustom range slider ala aplikasi fintech modern */
    input[type="range"].med-slider {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 8px;
      border-radius: 9999px;
      background: #e2e8f0;
      outline: none;
      cursor: pointer;
    }

    input[type="range"].med-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: #0d9488;
      border: 3px solid #ffffff;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.25);
      transition: transform 0.15s ease, background-color 0.15s ease;
    }

    input[type="range"].med-slider::-webkit-slider-thumb:hover {
      transform: scale(1.1);
      background: #0f766e;
    }

    input[type="range"].med-slider::-moz-range-thumb {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: #0d9488;
      border: 3px solid #ffffff;
      box-shadow: 0 2px 6px rgba(15, 23, 42, 0.25);
      transition: transform 0.15s ease, background-color 0.15s ease;
    }

    /* Animasi transisi halus */
    @keyframes fadeSlideIn {
      from {
        opacity: 0;
        transform: translateY(6px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .animate-fade-in {
      animation: fadeSlideIn 0.22s ease-out forwards;
    }

    /* Styling cetak / simpan PDF 1 halaman */
    @media print {
      @page {
        size: A4 portrait;
        margin: 10mm;
      }

      body {
        background: #ffffff !important;
        color: #0f172a !important;
        font-size: 11px !important;
      }

      .no-print {
        display: none !important;
      }

      .print-only-container {
        width: 100% !important;
        max-width: 100% !important;
        margin: 0 !important;
        padding: 14px !important;
        box-shadow: none !important;
        border: 1px solid #cbd5e1 !important;
        page-break-inside: avoid;
      }

      .print-card {
        box-shadow: none !important;
        border: 1px solid #e2e8f0 !important;
        padding: 10px !important;
      }

      textarea.pitch-editor {
        border: 1px solid #cbd5e1 !important;
        background: #f8fafc !important;
        min-height: 72px !important;
        font-size: 10.5px !important;
      }
    }
  </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:Inter, system-ui, -apple-system, BlinkMacSystemFont, sans-serif;font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0, 0, 0, 0);white-space:nowrap;border-width:0}.fixed{position:fixed}.sticky{position:sticky}.bottom-5{bottom:1.25rem}.right-5{right:1.25rem}.top-0{top:0px}.z-30{z-index:30}.z-50{z-index:50}.mx-0\.5{margin-left:0.125rem;margin-right:0.125rem}.mx-auto{margin-left:auto;margin-right:auto}.-mb-px{margin-bottom:-1px}.mb-2{margin-bottom:0.5rem}.mb-3{margin-bottom:0.75rem}.mr-0\.5{margin-right:0.125rem}.mt-0\.5{margin-top:0.125rem}.mt-1{margin-top:0.25rem}.mt-1\.5{margin-top:0.375rem}.mt-2{margin-top:0.5rem}.mt-2\.5{margin-top:0.625rem}.mt-3{margin-top:0.75rem}.mt-3\.5{margin-top:0.875rem}.mt-4{margin-top:1rem}.mt-5{margin-top:1.25rem}.block{display:block}.inline-block{display:inline-block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-10{height:2.5rem}.h-2{height:0.5rem}.h-2\.5{height:0.625rem}.h-3\.5{height:0.875rem}.h-4{height:1rem}.h-5{height:1.25rem}.h-8{height:2rem}.h-auto{height:auto}.h-1\.5{height:0.375rem}.min-h-screen{min-height:100vh}.w-10{width:2.5rem}.w-2{width:0.5rem}.w-2\.5{width:0.625rem}.w-28{width:7rem}.w-3\.5{width:0.875rem}.w-4{width:1rem}.w-5{width:1.25rem}.w-8{width:2rem}.w-full{width:100%}.w-px{width:1px}.w-1\.5{width:0.375rem}.min-w-\[320px\]{min-width:320px}.max-w-7xl{max-width:80rem}.max-w-sm{max-width:24rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.select-none{-webkit-user-select:none;user-select:none}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-start{align-items:flex-start}.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.gap-6{gap:1.5rem}.space-y-2 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.5rem * var(--tw-space-y-reverse))}.space-y-2\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.625rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.625rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.25rem * var(--tw-space-y-reverse))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.space-y-1\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.375rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.375rem * var(--tw-space-y-reverse))}.overflow-x-auto{overflow-x:auto}.rounded-2xl{border-radius:1rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-md{border-radius:0.375rem}.rounded-xl{border-radius:0.75rem}.rounded-t-xl{border-top-left-radius:0.75rem;border-top-right-radius:0.75rem}.border{border-width:1px}.border-b{border-bottom-width:1px}.border-b-2{border-bottom-width:2px}.border-t{border-top-width:1px}.border-dashed{border-style:dashed}.border-amber-200\/80{border-color:rgb(253 230 138 / 0.8)}.border-medteal-200\/80{border-color:rgb(153 246 228 / 0.8)}.border-medteal-600{--tw-border-opacity:1;border-color:rgb(13 148 136 / var(--tw-border-opacity, 1))}.border-medteal-600\/30{border-color:rgb(13 148 136 / 0.3)}.border-slate-100{--tw-border-opacity:1;border-color:rgb(241 245 249 / var(--tw-border-opacity, 1))}.border-slate-200{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.border-slate-200\/80{border-color:rgb(226 232 240 / 0.8)}.border-slate-200\/90{border-color:rgb(226 232 240 / 0.9)}.border-slate-300{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.border-slate-700{--tw-border-opacity:1;border-color:rgb(51 65 85 / var(--tw-border-opacity, 1))}.border-slate-800{--tw-border-opacity:1;border-color:rgb(30 41 59 / var(--tw-border-opacity, 1))}.border-transparent{border-color:transparent}.border-amber-200\/70{border-color:rgb(253 230 138 / 0.7)}.border-medteal-200\/70{border-color:rgb(153 246 228 / 0.7)}.border-medteal-700{--tw-border-opacity:1;border-color:rgb(15 118 110 / var(--tw-border-opacity, 1))}.bg-amber-100{--tw-bg-opacity:1;background-color:rgb(254 243 199 / var(--tw-bg-opacity, 1))}.bg-amber-50{--tw-bg-opacity:1;background-color:rgb(255 251 235 / var(--tw-bg-opacity, 1))}.bg-amber-50\/40{background-color:rgb(255 251 235 / 0.4)}.bg-medamber-600{--tw-bg-opacity:1;background-color:rgb(217 119 6 / var(--tw-bg-opacity, 1))}.bg-medteal-50{--tw-bg-opacity:1;background-color:rgb(240 253 250 / var(--tw-bg-opacity, 1))}.bg-medteal-50\/40{background-color:rgb(240 253 250 / 0.4)}.bg-medteal-50\/70{background-color:rgb(240 253 250 / 0.7)}.bg-medteal-600{--tw-bg-opacity:1;background-color:rgb(13 148 136 / var(--tw-bg-opacity, 1))}.bg-slate-200{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-slate-50\/70{background-color:rgb(248 250 252 / 0.7)}.bg-slate-900{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-white\/95{background-color:rgb(255 255 255 / 0.95)}.bg-medteal-50\/30{background-color:rgb(240 253 250 / 0.3)}.bg-medteal-700{--tw-bg-opacity:1;background-color:rgb(15 118 110 / var(--tw-bg-opacity, 1))}.bg-rose-50{--tw-bg-opacity:1;background-color:rgb(255 241 242 / var(--tw-bg-opacity, 1))}.bg-rose-600{--tw-bg-opacity:1;background-color:rgb(225 29 72 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-slate-50\/80{background-color:rgb(248 250 252 / 0.8)}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.from-medteal-50\/80{--tw-gradient-from:rgb(240 253 250 / 0.8) var(--tw-gradient-from-position);--tw-gradient-to:rgb(240 253 250 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-medteal-600{--tw-gradient-from:#0d9488 var(--tw-gradient-from-position);--tw-gradient-to:rgb(13 148 136 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-slate-50{--tw-gradient-from:#f8fafc var(--tw-gradient-from-position);--tw-gradient-to:rgb(248 250 252 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.via-white{--tw-gradient-to:rgb(255 255 255 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #fff var(--tw-gradient-via-position), var(--tw-gradient-to)}.to-amber-50\/40{--tw-gradient-to:rgb(255 251 235 / 0.4) var(--tw-gradient-to-position)}.to-medteal-50\/40{--tw-gradient-to:rgb(240 253 250 / 0.4) var(--tw-gradient-to-position)}.to-slate-50{--tw-gradient-to:#f8fafc var(--tw-gradient-to-position)}.to-slate-800{--tw-gradient-to:#1e293b var(--tw-gradient-to-position)}.p-3{padding:0.75rem}.p-3\.5{padding:0.875rem}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-6{padding-top:1.5rem;padding-bottom:1.5rem}.pb-3\.5{padding-bottom:0.875rem}.pb-4{padding-bottom:1rem}.pb-px{padding-bottom:1px}.pt-3{padding-top:0.75rem}.pt-3\.5{padding-top:0.875rem}.pt-4{padding-top:1rem}.pt-5{padding-top:1.25rem}.text-left{text-align:left}.text-right{text-align:right}.text-\[11px\]{font-size:11px}.text-base{font-size:1rem;line-height:1.5rem}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-bold{font-weight:700}.font-extrabold{font-weight:800}.font-medium{font-weight:500}.font-semibold{font-weight:600}.uppercase{text-transform:uppercase}.tabular-nums{--tw-numeric-spacing:tabular-nums;font-variant-numeric:var(--tw-ordinal) var(--tw-slashed-zero) var(--tw-numeric-figure) var(--tw-numeric-spacing) var(--tw-numeric-fraction)}.leading-relaxed{line-height:1.625}.tracking-tight{letter-spacing:-0.025em}.tracking-wider{letter-spacing:0.05em}.text-medamber-600{--tw-text-opacity:1;color:rgb(217 119 6 / var(--tw-text-opacity, 1))}.text-medamber-700{--tw-text-opacity:1;color:rgb(180 83 9 / var(--tw-text-opacity, 1))}.text-medteal-600{--tw-text-opacity:1;color:rgb(13 148 136 / var(--tw-text-opacity, 1))}.text-medteal-700{--tw-text-opacity:1;color:rgb(15 118 110 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-600{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.text-slate-700{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.text-slate-800{--tw-text-opacity:1;color:rgb(30 41 59 / var(--tw-text-opacity, 1))}.text-slate-900{--tw-text-opacity:1;color:rgb(15 23 42 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-medteal-800{--tw-text-opacity:1;color:rgb(17 94 89 / var(--tw-text-opacity, 1))}.text-rose-600{--tw-text-opacity:1;color:rgb(225 29 72 / var(--tw-text-opacity, 1))}.text-rose-700{--tw-text-opacity:1;color:rgb(190 18 60 / var(--tw-text-opacity, 1))}.antialiased{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.shadow-md{--tw-shadow:0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 4px 6px -1px var(--tw-shadow-color), 0 2px 4px -2px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.ring-1{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(1px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.ring-2{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.ring-inset{--tw-ring-inset:inset}.ring-amber-600\/20{--tw-ring-color:rgb(217 119 6 / 0.2)}.ring-medteal-600\/20{--tw-ring-color:rgb(13 148 136 / 0.2)}.ring-rose-600\/20{--tw-ring-color:rgb(225 29 72 / 0.2)}.backdrop-blur{--tw-backdrop-blur:blur(8px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.selection\:bg-medteal-100 *::selection{--tw-bg-opacity:1;background-color:rgb(204 251 241 / var(--tw-bg-opacity, 1))}.selection\:text-medteal-800 *::selection{--tw-text-opacity:1;color:rgb(17 94 89 / var(--tw-text-opacity, 1))}.selection\:bg-medteal-100::selection{--tw-bg-opacity:1;background-color:rgb(204 251 241 / var(--tw-bg-opacity, 1))}.selection\:text-medteal-800::selection{--tw-text-opacity:1;color:rgb(17 94 89 / var(--tw-text-opacity, 1))}.hover\:border-amber-500:hover{--tw-border-opacity:1;border-color:rgb(245 158 11 / var(--tw-border-opacity, 1))}.hover\:border-medteal-600:hover{--tw-border-opacity:1;border-color:rgb(13 148 136 / var(--tw-border-opacity, 1))}.hover\:border-slate-800:hover{--tw-border-opacity:1;border-color:rgb(30 41 59 / var(--tw-border-opacity, 1))}.hover\:border-slate-300:hover{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.hover\:bg-amber-50\/40:hover{background-color:rgb(255 251 235 / 0.4)}.hover\:bg-medteal-50:hover{--tw-bg-opacity:1;background-color:rgb(240 253 250 / var(--tw-bg-opacity, 1))}.hover\:bg-medteal-50\/50:hover{background-color:rgb(240 253 250 / 0.5)}.hover\:bg-medteal-600:hover{--tw-bg-opacity:1;background-color:rgb(13 148 136 / var(--tw-bg-opacity, 1))}.hover\:bg-medteal-700:hover{--tw-bg-opacity:1;background-color:rgb(15 118 110 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-100:hover{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-50:hover{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-800:hover{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-900:hover{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-200:hover{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.hover\:text-medteal-700:hover{--tw-text-opacity:1;color:rgb(15 118 110 / var(--tw-text-opacity, 1))}.hover\:text-slate-900:hover{--tw-text-opacity:1;color:rgb(15 23 42 / var(--tw-text-opacity, 1))}.hover\:text-white:hover{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.hover\:underline:hover{-webkit-text-decoration-line:underline;text-decoration-line:underline}.focus\:border-medteal-600:focus{--tw-border-opacity:1;border-color:rgb(13 148 136 / var(--tw-border-opacity, 1))}.focus\:bg-white:focus{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}.focus\:ring-2:focus{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.focus\:ring-medteal-600\/20:focus{--tw-ring-color:rgb(13 148 136 / 0.2)}.group:hover .group-hover\:text-medamber-700{--tw-text-opacity:1;color:rgb(180 83 9 / var(--tw-text-opacity, 1))}@media (min-width: 640px){.sm\:inline-block{display:inline-block}.sm\:w-32{width:8rem}.sm\:w-60{width:15rem}.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:flex-row{flex-direction:row}.sm\:items-end{align-items:flex-end}.sm\:items-center{align-items:center}.sm\:gap-2{gap:0.5rem}.sm\:p-5{padding:1.25rem}.sm\:p-6{padding:1.5rem}.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}.sm\:text-right{text-align:right}.sm\:text-2xl{font-size:1.5rem;line-height:2rem}.sm\:text-lg{font-size:1.125rem;line-height:1.75rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}.sm\:text-xl{font-size:1.25rem;line-height:1.75rem}}@media (min-width: 768px){.md\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}}@media (min-width: 1024px){.lg\:sticky{position:sticky}.lg\:top-24{top:6rem}.lg\:col-span-5{grid-column:span 5 / span 5}.lg\:col-span-7{grid-column:span 7 / span 7}.lg\:grid-cols-12{grid-template-columns:repeat(12, minmax(0, 1fr))}.lg\:flex-row{flex-direction:row}.lg\:items-start{align-items:flex-start}.lg\:items-center{align-items:center}.lg\:justify-between{justify-content:space-between}.lg\:px-8{padding-left:2rem;padding-right:2rem}}</style></head>
<body class="min-h-screen bg-slate-50 text-slate-800 antialiased selection:bg-medteal-100 selection:text-medteal-800">
  <!-- Komponen Toast / Message Box (pengganti alert()) -->
  <div id="toastMessage" role="status" aria-live="polite" class="no-print fixed bottom-5 right-5 z-50 max-w-sm rounded-xl border border-slate-700 bg-slate-900 px-4 py-3 text-sm font-medium text-white shadow-xl transition-all">
    <div class="flex items-center gap-2.5">
      <span class="inline-block h-2.5 w-2.5 shrink-0 rounded-full bg-medteal-400"></span>
      <span id="toastText">Kode HTML lengkap (index.html) berhasil disalin.</span>
    </div>
  </div>

  <!-- Header & 4 Tab Navigasi Cepat -->
  <header class="no-print sticky top-0 z-30 border-b border-slate-200/90 bg-white/95 backdrop-blur">
    <div class="mx-auto max-w-7xl px-4 pt-3.5 sm:px-6 lg:px-8">
      <div class="flex flex-col gap-3 lg:flex-row lg:items-center lg:justify-between">
        <!-- Identitas Aplikasi -->
        <div class="flex items-center gap-3">
          <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-gradient-to-br from-medteal-600 to-slate-800 text-white shadow-sm">
            <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v12m6-6H6"></path>
            </svg>
          </div>
          <div>
            <div class="flex flex-wrap items-center gap-2">
              <h1 class="text-base font-extrabold tracking-tight text-slate-900 sm:text-lg">
                MedFund Studio
              </h1>
              <span class="rounded-full bg-medteal-50 px-2.5 py-0.5 text-[11px] font-bold text-medteal-700 ring-1 ring-inset ring-medteal-600/20">
                Interactive Funding &amp; Deal Room
              </span>
            </div>
            <p class="text-xs text-slate-500">
              Bab 10 (Barringer &amp; Ireland) • Simulasi Pendanaan Usaha Kesehatan &amp; Farmasi
            </p>
          </div>
        </div>

        <!-- Preset Cepat Profil Usaha + Aksi Salin & Bagikan -->
        <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
          <span class="mr-0.5 text-[11px] font-bold uppercase tracking-wider text-slate-400">Profil:</span>
          <button type="button" data-preset="apotek" class="preset-btn rounded-lg border border-slate-200 bg-white px-2.5 py-1.5 text-xs font-semibold text-slate-700 shadow-2xs transition hover:border-medteal-600 hover:bg-medteal-50 hover:text-medteal-700 border-medteal-600 bg-medteal-50 text-medteal-700">
            Apotek &amp; Farmasi
          </button>
          <button type="button" data-preset="klinik" class="preset-btn rounded-lg border border-slate-200 bg-white px-2.5 py-1.5 text-xs font-semibold text-slate-700 shadow-2xs transition hover:border-medteal-600 hover:bg-medteal-50 hover:text-medteal-700">
            Klinik Pratama
          </button>
          <button type="button" data-preset="healthtech" class="preset-btn rounded-lg border border-slate-200 bg-white px-2.5 py-1.5 text-xs font-semibold text-slate-700 shadow-2xs transition hover:border-medteal-600 hover:bg-medteal-50 hover:text-medteal-700">
            Healthtech / Alkes
          </button>

          <span class="mx-0.5 hidden h-5 w-px bg-slate-200 sm:inline-block" aria-hidden="true"></span>

          <button id="shareAppBtn" type="button" class="inline-flex items-center gap-1.5 rounded-lg border border-medteal-600/30 bg-medteal-50 px-3 py-1.5 text-xs font-bold text-medteal-700 shadow-2xs transition hover:bg-medteal-600 hover:text-white">
            <svg class="h-3.5 w-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z"></path>
            </svg>
            <span>Bagikan</span>
          </button>

          <button id="copyHtmlSourceBtn" type="button" class="inline-flex items-center gap-1.5 rounded-lg border border-slate-800 bg-slate-900 px-3 py-1.5 text-xs font-bold text-white shadow-2xs transition hover:bg-slate-800">
            <svg class="h-3.5 w-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
            </svg>
            <span>Salin Kode HTML</span>
          </button>
        </div>
      </div>

      <!-- 4 Tab Navigasi Cepat -->
      <nav aria-label="Navigasi utama tahapan pendanaan" class="mt-3.5 -mb-px flex gap-1.5 overflow-x-auto pb-px">
        <button type="button" data-tab="tab-lab" class="tab-btn flex shrink-0 items-center gap-2 rounded-t-xl border-b-2 border-medteal-600 bg-medteal-50/70 px-4 py-2.5 text-xs font-bold text-medteal-700 transition sm:text-sm">
          <span class="flex h-5 w-5 items-center justify-center rounded-full bg-medteal-600 text-[11px] font-bold text-white">1</span>
          <span>Lab Biaya &amp; Runway</span>
        </button>

        <button type="button" data-tab="tab-dealroom" class="tab-btn flex shrink-0 items-center gap-2 rounded-t-xl border-b-2 border-transparent px-4 py-2.5 text-xs font-semibold text-slate-600 transition hover:bg-slate-100 hover:text-slate-900 sm:text-sm">
          <span class="flex h-5 w-5 items-center justify-center rounded-full bg-slate-200 text-[11px] font-bold text-slate-700">2</span>
          <span>Ruang Negosiasi (Deal Room)</span>
        </button>

        <button type="button" data-tab="tab-stress" class="tab-btn flex shrink-0 items-center gap-2 rounded-t-xl border-b-2 border-transparent px-4 py-2.5 text-xs font-semibold text-slate-600 transition hover:bg-slate-100 hover:text-slate-900 sm:text-sm">
          <span class="flex h-5 w-5 items-center justify-center rounded-full bg-slate-200 text-[11px] font-bold text-slate-700">3</span>
          <span>Stress Test Arus Kas</span>
        </button>

        <button type="button" data-tab="tab-pitch" class="tab-btn flex shrink-0 items-center gap-2 rounded-t-xl border-b-2 border-transparent px-4 py-2.5 text-xs font-semibold text-slate-600 transition hover:bg-slate-100 hover:text-slate-900 sm:text-sm">
          <span class="flex h-5 w-5 items-center justify-center rounded-full bg-slate-200 text-[11px] font-bold text-slate-700">4</span>
          <span>Generator One-Pager Pitch</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Tata Letak Split-Screen Utama -->
  <main class="mx-auto max-w-7xl px-4 py-6 sm:px-6 lg:px-8">
    <div class="grid grid-cols-1 gap-6 lg:grid-cols-12 lg:items-start">
      <!-- Kolom Kiri (7/12 di desktop): Workspace Tab Aktif -->
      <section class="no-print space-y-6 lg:col-span-7" aria-label="Workspace simulasi pendanaan">
        <!-- ========================================================= -->
        <!-- TAB 1: LAB BIAYA & RUNWAY                                 -->
        <!-- ========================================================= -->
        <div id="tab-lab" class="tab-panel animate-fade-in space-y-6">
          <div class="rounded-2xl border border-slate-200/80 bg-white p-5 shadow-sm sm:p-6">
            <div class="flex flex-col justify-between gap-3 border-b border-slate-100 pb-4 sm:flex-row sm:items-center">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-medteal-600">Tahap 01 • Parameter Keuangan</span>
                <h2 class="mt-0.5 text-lg font-bold text-slate-900 sm:text-xl">Lab Biaya &amp; Estimasi Runway</h2>
              </div>
              <div class="w-full sm:w-60">
                <label for="businessNameInput" class="sr-only">Nama Usaha Kesehatan/Farmasi</label>
                <input id="businessNameInput" type="text" placeholder="Nama usaha (cth: Apotek Sehat Prima)" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-semibold text-slate-800 focus:border-medteal-600 focus:bg-white focus:outline-none focus:ring-2 focus:ring-medteal-600/20">
              </div>
            </div>

            <!-- 4 Slider Interaktif Utama -->
            <div class="mt-5 space-y-5">
              <!-- Slider 1: Modal Awal -->
              <div class="rounded-xl border border-slate-100 bg-slate-50/70 p-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <div>
                    <label for="modalSlider" class="text-sm font-bold text-slate-800">Modal Awal Tersedia</label>
                    <p class="text-xs text-slate-500">Kas pendiri, tabungan, atau modal awal perizinan &amp; stok obat/alkes</p>
                  </div>
                  <div class="flex items-center gap-1.5 rounded-lg border border-slate-200 bg-white px-2.5 py-1.5 shadow-2xs">
                    <span class="text-xs font-bold text-slate-400">Rp</span>
                    <input id="modalNumber" type="text" inputmode="numeric" aria-label="Nominal Modal Awal Rupiah" class="tabular-nums w-28 text-right text-sm font-extrabold text-slate-900 focus:outline-none sm:w-32">
                  </div>
                </div>
                <input id="modalSlider" type="range" min="100000000" max="5000000000" step="25000000" class="med-slider mt-3.5">
                <div class="mt-1.5 flex justify-between text-[11px] font-medium text-slate-400 tabular-nums">
                  <span>Rp 100 Jt</span>
                  <span>Rp 1,5 M</span>
                  <span>Rp 3 M</span>
                  <span>Rp 5 M</span>
                </div>
              </div>

              <!-- Slider 2: Biaya Operasional Bulanan -->
              <div class="rounded-xl border border-slate-100 bg-slate-50/70 p-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <div>
                    <label for="opexSlider" class="text-sm font-bold text-slate-800">Biaya Operasional Bulanan (OpEx)</label>
                    <p class="text-xs text-slate-500">Gaji apoteker/nakes, sewa ruang, utilitas, dan beban operasional rutin</p>
                  </div>
                  <div class="flex items-center gap-1.5 rounded-lg border border-slate-200 bg-white px-2.5 py-1.5 shadow-2xs">
                    <span class="text-xs font-bold text-slate-400">Rp</span>
                    <input id="opexNumber" type="text" inputmode="numeric" aria-label="Nominal Biaya Operasional Bulanan Rupiah" class="tabular-nums w-28 text-right text-sm font-extrabold text-slate-900 focus:outline-none sm:w-32">
                  </div>
                </div>
                <input id="opexSlider" type="range" min="20000000" max="1200000000" step="5000000" class="med-slider mt-3.5">
                <div class="mt-1.5 flex justify-between text-[11px] font-medium text-slate-400 tabular-nums">
                  <span>Rp 20 Jt/bln</span>
                  <span>Rp 300 Jt/bln</span>
                  <span>Rp 750 Jt/bln</span>
                  <span>Rp 1,2 M/bln</span>
                </div>
              </div>

              <!-- Slider 3: Target Omzet Bulanan -->
              <div class="rounded-xl border border-slate-100 bg-slate-50/70 p-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <div>
                    <label for="revenueSlider" class="text-sm font-bold text-slate-800">Target Omzet Bulanan</label>
                    <p class="text-xs text-slate-500">Estimasi pendapatan resep, tindakan medis, atau penjualan alkes/bulan</p>
                  </div>
                  <div class="flex items-center gap-1.5 rounded-lg border border-slate-200 bg-white px-2.5 py-1.5 shadow-2xs">
                    <span class="text-xs font-bold text-slate-400">Rp</span>
                    <input id="revenueNumber" type="text" inputmode="numeric" aria-label="Nominal Target Omzet Bulanan Rupiah" class="tabular-nums w-28 text-right text-sm font-extrabold text-medteal-700 focus:outline-none sm:w-32">
                  </div>
                </div>
                <input id="revenueSlider" type="range" min="0" max="1800000000" step="10000000" class="med-slider mt-3.5">
                <div class="mt-1.5 flex justify-between text-[11px] font-medium text-slate-400 tabular-nums">
                  <span>Rp 0</span>
                  <span>Rp 450 Jt/bln</span>
                  <span>Rp 1 M/bln</span>
                  <span>Rp 1,8 M/bln</span>
                </div>
              </div>

              <!-- Slider 4: Persentase Saham Ditawarkan -->
              <div class="rounded-xl border border-slate-100 bg-slate-50/70 p-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                  <div>
                    <label for="equitySlider" class="text-sm font-bold text-slate-800">Persentase Saham Ditawarkan</label>
                    <p class="text-xs text-slate-500">Porsi ekuitas yang siap dilepas untuk investor/mitra strategis</p>
                  </div>
                  <div class="flex items-center gap-2 rounded-lg border border-slate-200 bg-white px-3 py-1.5 shadow-2xs">
                    <span id="equityBadge" class="tabular-nums text-sm font-extrabold text-medamber-600">12%</span>
                    <span class="text-xs font-medium text-slate-400">| Pendiri <strong id="founderKeepBadge" class="text-slate-700">88%</strong></span>
                  </div>
                </div>
                <input id="equitySlider" type="range" min="0" max="49" step="1" class="med-slider mt-3.5">
                <div class="mt-1.5 flex justify-between text-[11px] font-medium text-slate-400 tabular-nums">
                  <span>0% (Tanpa Dilusi)</span>
                  <span>15%</span>
                  <span>30%</span>
                  <span>49%</span>
                </div>
              </div>
            </div>

            <!-- Parameter Pendukung: Margin Kotor & Tingkat Realisasi Omzet Awal -->
            <div class="mt-5 grid grid-cols-1 gap-4 border-t border-slate-100 pt-5 sm:grid-cols-2">
              <div>
                <div class="flex justify-between text-xs font-semibold text-slate-700">
                  <label for="marginSlider">Estimasi Margin Kotor</label>
                  <span id="marginValue" class="tabular-nums font-bold text-medteal-700">28%</span>
                </div>
                <input id="marginSlider" type="range" min="15" max="75" step="1" class="med-slider mt-2">
                <p class="mt-1 text-[11px] text-slate-500">Margin kotor obat/alkes/layanan kesehatan sebelum OpEx.</p>
              </div>
              <div>
                <div class="flex justify-between text-xs font-semibold text-slate-700">
                  <label for="rampSlider">Realisasi Omzet Awal</label>
                  <span id="rampValue" class="tabular-nums font-bold text-medamber-600">65%</span>
                </div>
                <input id="rampSlider" type="range" min="20" max="100" step="5" class="med-slider mt-2">
                <p class="mt-1 text-[11px] text-slate-500">Persentase target omzet yang terealisasi pada fase awal.</p>
              </div>
            </div>
          </div>

          <!-- Ringkasan Teori Bab 10 (Barringer & Ireland) -->
          <div class="rounded-2xl border border-medteal-200/80 bg-gradient-to-br from-medteal-50/80 via-white to-slate-50 p-5 shadow-sm">
            <div class="flex items-start gap-3">
              <div class="mt-0.5 flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-medteal-600 text-xs font-bold text-white">
                B10
              </div>
              <div class="space-y-2 text-xs leading-relaxed text-slate-600 sm:text-sm">
                <h3 class="font-bold text-slate-900">Landasan Teori Pendanaan Bab 10 untuk Kesehatan &amp; Farmasi</h3>
                <p>
                  Menurut Barringer &amp; Ireland (Chapter 10), pendiri usaha kesehatan dan farmasi perlu menyeimbangkan <span class="font-semibold text-slate-800">kebutuhan kas pra-operasional</span> (izin SIA/SIPA/klinik, stok obat/alkes, siklus klaim) dengan <span class="font-semibold text-slate-800">biaya modal</span> (dilusi ekuitas vs. cicilan utang).
                </p>
              </div>
            </div>
          </div>
        </div>

        <!-- ========================================================= -->
        <!-- TAB 2: RUANG NEGOSIASI (DEAL ROOM)                        -->
        <!-- ========================================================= -->
        <div id="tab-dealroom" class="tab-panel hidden animate-fade-in space-y-6">
          <div class="rounded-2xl border border-slate-200/80 bg-white p-5 shadow-sm sm:p-6">
            <div class="flex flex-col justify-between gap-2 border-b border-slate-100 pb-4 sm:flex-row sm:items-center">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-medteal-600">Tahap 02 • Simulasi Tawaran Dana</span>
                <h2 class="mt-0.5 text-lg font-bold text-slate-900 sm:text-xl">Ruang Negosiasi (Virtual Deal Room)</h2>
              </div>
              <span class="inline-flex items-center gap-1.5 rounded-full bg-amber-50 px-3 py-1 text-xs font-semibold text-medamber-700 ring-1 ring-inset ring-amber-600/20">
                Klik "Simulasikan Deal" untuk membandingkan
              </span>
            </div>

            <p class="mt-3 text-xs leading-relaxed text-slate-600 sm:text-sm">
              Bandingkan 4 skema pendanaan berbasis Bab 10 berikut berdasarkan parameter modal, biaya operasional, dan porsi saham Anda.
            </p>

            <!-- Grid 4 Kartu Tawaran Pendanaan -->
            <div id="dealCardsGrid" class="mt-5 grid grid-cols-1 gap-4 md:grid-cols-2">
            <article class="flex flex-col justify-between rounded-2xl border border-slate-200 bg-white hover:border-slate-300 p-4 shadow-2xs transition">
              <div>
                <div class="flex flex-wrap items-center justify-between gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-[11px] font-bold text-slate-700">
                    Bab 10 • Bootstrapping &amp; Kredit Vendor
                  </span>
                  <span class="rounded-full bg-medteal-600 px-2.5 py-0.5 text-[11px] font-bold text-white">Terpilih</span>
                </div>

                <h3 class="mt-2.5 text-base font-extrabold text-slate-900">Bootstrapping &amp; Vendor Credit Alkes</h3>
                <p class="mt-1 text-xs leading-relaxed text-slate-500">Tempo pembayaran PBF/distributor alkes &amp; obat plus efisiensi kas internal.</p>

                <div class="mt-3.5 grid grid-cols-2 gap-2 rounded-xl bg-slate-50 p-3 text-xs">
                  <div>
                    <span class="text-[11px] text-slate-400">Dukungan Dana</span>
                    <p class="tabular-nums font-bold text-medteal-700">+Rp 142.500.000</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Cicilan / Bln</span>
                    <p class="tabular-nums font-bold text-slate-800">Rp 31.350.000</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Sisa Saham Pendiri</span>
                    <p class="tabular-nums font-bold text-slate-900">100%</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Runway Baru</span>
                    <p class="tabular-nums font-bold text-medamber-700">7,9 bln</p>
                  </div>
                </div>
              </div>

              <div class="mt-4 flex items-center gap-2">
                <button type="button" data-sim-deal="bootstrap" class="sim-deal-btn flex-1 rounded-xl border border-slate-200 bg-white text-slate-800 hover:border-medteal-600 hover:text-medteal-700 px-3 py-2 text-xs font-bold transition">
                  Simulasikan Deal
                </button>
                <button type="button" data-pick-deal="bootstrap" class="pick-deal-btn rounded-xl bg-slate-900 text-white px-3 py-2 text-xs font-bold transition">
                  Aktif
                </button>
              </div>
            </article>
          
            <article class="flex flex-col justify-between rounded-2xl border border-slate-200 bg-white hover:border-slate-300 p-4 shadow-2xs transition">
              <div>
                <div class="flex flex-wrap items-center justify-between gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-[11px] font-bold text-slate-700">
                    Bab 10 • Debt Financing
                  </span>
                  
                </div>

                <h3 class="mt-2.5 text-base font-extrabold text-slate-900">Pinjaman Pemerintah / KUR Kesehatan</h3>
                <p class="mt-1 text-xs leading-relaxed text-slate-500">Pembiayaan pinjaman bersubsidi/terjangkau untuk modal kerja &amp; fasilitas.</p>

                <div class="mt-3.5 grid grid-cols-2 gap-2 rounded-xl bg-slate-50 p-3 text-xs">
                  <div>
                    <span class="text-[11px] text-slate-400">Dukungan Dana</span>
                    <p class="tabular-nums font-bold text-medteal-700">+Rp 390.000.000</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Cicilan / Bln</span>
                    <p class="tabular-nums font-bold text-slate-800">Rp 12.978.333</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Sisa Saham Pendiri</span>
                    <p class="tabular-nums font-bold text-slate-900">100%</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Runway Baru</span>
                    <p class="tabular-nums font-bold text-medamber-700">12,7 bln</p>
                  </div>
                </div>
              </div>

              <div class="mt-4 flex items-center gap-2">
                <button type="button" data-sim-deal="kur" class="sim-deal-btn flex-1 rounded-xl border border-slate-200 bg-white text-slate-800 hover:border-medteal-600 hover:text-medteal-700 px-3 py-2 text-xs font-bold transition">
                  Simulasikan Deal
                </button>
                <button type="button" data-pick-deal="kur" class="pick-deal-btn rounded-xl bg-slate-100 text-slate-700 hover:bg-slate-200 px-3 py-2 text-xs font-bold transition">
                  Pilih
                </button>
              </div>
            </article>
          
            <article class="flex flex-col justify-between rounded-2xl border border-medteal-600 bg-medteal-50/30 ring-2 ring-medteal-600/20 p-4 shadow-2xs transition">
              <div>
                <div class="flex flex-wrap items-center justify-between gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-[11px] font-bold text-slate-700">
                    Bab 10 • Equity / Smart Money
                  </span>
                  
                </div>

                <h3 class="mt-2.5 text-base font-extrabold text-slate-900">Angel Investor (Dokter / Praktisi)</h3>
                <p class="mt-1 text-xs leading-relaxed text-slate-500">Modal ekuitas dari praktisi/dokter senior beserta jejaring klinis.</p>

                <div class="mt-3.5 grid grid-cols-2 gap-2 rounded-xl bg-slate-50 p-3 text-xs">
                  <div>
                    <span class="text-[11px] text-slate-400">Dukungan Dana</span>
                    <p class="tabular-nums font-bold text-medteal-700">+Rp 159.600.000</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Cicilan / Bln</span>
                    <p class="tabular-nums font-bold text-slate-800">Rp 0</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Sisa Saham Pendiri</span>
                    <p class="tabular-nums font-bold text-slate-900">88%</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Runway Baru</span>
                    <p class="tabular-nums font-bold text-medamber-700">11,8 bln</p>
                  </div>
                </div>
              </div>

              <div class="mt-4 flex items-center gap-2">
                <button type="button" data-sim-deal="angel" class="sim-deal-btn flex-1 rounded-xl border border-medteal-700 bg-medteal-700 text-white px-3 py-2 text-xs font-bold transition">
                  Simulasikan Deal
                </button>
                <button type="button" data-pick-deal="angel" class="pick-deal-btn rounded-xl bg-slate-100 text-slate-700 hover:bg-slate-200 px-3 py-2 text-xs font-bold transition">
                  Pilih
                </button>
              </div>
            </article>
          
            <article class="flex flex-col justify-between rounded-2xl border border-slate-200 bg-white hover:border-slate-300 p-4 shadow-2xs transition">
              <div>
                <div class="flex flex-wrap items-center justify-between gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-[11px] font-bold text-slate-700">
                    Bab 10 • Community / Alternative
                  </span>
                  
                </div>

                <h3 class="mt-2.5 text-base font-extrabold text-slate-900">Crowdfunding Kesehatan</h3>
                <p class="mt-1 text-xs leading-relaxed text-slate-500">Pendanaan kolektif dari komunitas, pasien, atau pendukung misi kesehatan.</p>

                <div class="mt-3.5 grid grid-cols-2 gap-2 rounded-xl bg-slate-50 p-3 text-xs">
                  <div>
                    <span class="text-[11px] text-slate-400">Dukungan Dana</span>
                    <p class="tabular-nums font-bold text-medteal-700">+Rp 272.025.000</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Cicilan / Bln</span>
                    <p class="tabular-nums font-bold text-slate-800">Rp 10.881.000</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Sisa Saham Pendiri</span>
                    <p class="tabular-nums font-bold text-slate-900">91%</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Runway Baru</span>
                    <p class="tabular-nums font-bold text-medamber-700">11,6 bln</p>
                  </div>
                </div>
              </div>

              <div class="mt-4 flex items-center gap-2">
                <button type="button" data-sim-deal="crowdfunding" class="sim-deal-btn flex-1 rounded-xl border border-slate-200 bg-white text-slate-800 hover:border-medteal-600 hover:text-medteal-700 px-3 py-2 text-xs font-bold transition">
                  Simulasikan Deal
                </button>
                <button type="button" data-pick-deal="crowdfunding" class="pick-deal-btn rounded-xl bg-slate-100 text-slate-700 hover:bg-slate-200 px-3 py-2 text-xs font-bold transition">
                  Pilih
                </button>
              </div>
            </article>
          </div>
          </div>

          <!-- Panel Perbandingan Simulasi Deal -->
          <div id="dealComparisonPanel" class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm sm:p-6">
            <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3.5">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-medamber-600">Perbandingan Langsung</span>
                <h3 id="simDealTitle" class="text-base font-bold text-slate-900 sm:text-lg">Simulasi Kesepakatan: Angel Investor (Dokter / Praktisi)</h3>
              </div>
              <button id="applySimulatedDealBtn" type="button" class="rounded-xl bg-medteal-600 px-4 py-2 text-xs font-bold text-white shadow-sm transition hover:bg-medteal-700">Gunakan Deal Ini ke Ringkasan</button>
            </div>

            <div id="dealComparisonContent" class="mt-4 space-y-4">
        <div class="grid grid-cols-1 gap-3 sm:grid-cols-3">
          <div class="rounded-xl border border-slate-100 bg-slate-50 p-3.5">
            <p class="text-[11px] font-semibold text-slate-500">Sisa Saham Pendiri</p>
            <p class="tabular-nums mt-1 text-lg font-extrabold text-slate-900">88%</p>
            <p class="tabular-nums mt-0.5 text-[11px] font-medium text-medamber-700">
              -12% vs. deal aktif
            </p>
          </div>

          <div class="rounded-xl border border-slate-100 bg-slate-50 p-3.5">
            <p class="text-[11px] font-semibold text-slate-500">Cicilan / Komitmen Bulanan</p>
            <p class="tabular-nums mt-1 text-lg font-extrabold text-slate-900">Rp 0<span class="text-xs font-medium text-slate-400">/bln</span></p>
            <p class="tabular-nums mt-0.5 text-[11px] font-medium text-medteal-700">
              -Rp 31.350.000/bln vs. aktif
            </p>
          </div>

          <div class="rounded-xl border border-slate-100 bg-slate-50 p-3.5">
            <p class="text-[11px] font-semibold text-slate-500">Dukungan Dana &amp; Runway</p>
            <p class="tabular-nums mt-1 text-lg font-extrabold text-medteal-700">+Rp 159.600.000</p>
            <p class="tabular-nums mt-0.5 text-[11px] font-medium text-slate-600">
              Runway: 11,8 bulan
            </p>
          </div>
        </div>

        <div class="grid grid-cols-1 gap-4 md:grid-cols-2">
          <div class="rounded-xl border border-medteal-200/70 bg-medteal-50/40 p-4">
            <h4 class="text-xs font-bold uppercase tracking-wider text-medteal-800">Keunggulan Utama</h4>
            <ul class="mt-2 space-y-1.5 text-xs leading-relaxed text-slate-700">
              <li class="flex items-start gap-2"><span class="mt-1 h-1.5 w-1.5 shrink-0 rounded-full bg-medteal-600"></span><span>Tanpa beban cicilan bulanan tetap sehingga arus kas awal lebih fleksibel.</span></li><li class="flex items-start gap-2"><span class="mt-1 h-1.5 w-1.5 shrink-0 rounded-full bg-medteal-600"></span><span>Mendapat smart money: jejaring rujukan, kredibilitas medis, dan bimbingan.</span></li>
            </ul>
          </div>

          <div class="rounded-xl border border-amber-200/70 bg-amber-50/40 p-4">
            <h4 class="text-xs font-bold uppercase tracking-wider text-medamber-800">Syarat &amp; Risiko</h4>
            <ul class="mt-2 space-y-1.5 text-xs leading-relaxed text-slate-700">
              <li class="flex items-start gap-2"><span class="mt-1 h-1.5 w-1.5 shrink-0 rounded-full bg-medamber-600"></span><span>Saham pendiri terdilusi sebesar 12%.</span></li><li class="flex items-start gap-2"><span class="mt-1 h-1.5 w-1.5 shrink-0 rounded-full bg-medamber-600"></span><span>Membutuhkan keselarasan target pertumbuhan dan tata kelola pelaporan.</span></li>
            </ul>
          </div>
        </div>

        <div class="rounded-xl border border-slate-200 bg-slate-50/80 p-3.5 text-xs text-slate-600">
          <span class="font-bold text-slate-800">Ketentuan Pemberi Dana:</span> Pelepasan 12% saham, pencapaian milestone ekspansi layanan, dan advisory klinis.
        </div>
      </div>
          </div>
        </div>

        <!-- ========================================================= -->
        <!-- TAB 3: STRESS TEST ARUS KAS                               -->
        <!-- ========================================================= -->
        <div id="tab-stress" class="tab-panel hidden animate-fade-in space-y-6">
          <div class="rounded-2xl border border-slate-200/80 bg-white p-5 shadow-sm sm:p-6">
            <div class="border-b border-slate-100 pb-4">
              <span class="text-xs font-bold uppercase tracking-wider text-medamber-600">Tahap 03 • Ketahanan Kas</span>
              <h2 class="mt-0.5 text-lg font-bold text-slate-900 sm:text-xl">Stress Test Arus Kas Kesehatan &amp; Farmasi</h2>
              <p class="mt-1 text-xs leading-relaxed text-slate-600 sm:text-sm">
                Uji ketahanan Cash Runway Anda terhadap guncangan operasional khas apotek, klinik, dan distribusi alat kesehatan.
              </p>
            </div>

            <!-- Tombol Skenario Darurat -->
            <div class="mt-5 grid grid-cols-1 gap-3 sm:grid-cols-2">
              <button id="stressBtnPermit" type="button" class="stress-toggle group flex flex-col justify-between rounded-xl border border-slate-200 bg-slate-50/70 p-4 text-left transition hover:border-amber-500 hover:bg-amber-50/40">
                <div class="flex items-start justify-between gap-2">
                  <span class="rounded-lg bg-amber-100 px-2 py-0.5 text-[11px] font-bold text-medamber-700">Skenario 01</span>
                  <span id="badgePermit" class="rounded-full bg-slate-200 px-2.5 py-0.5 text-[11px] font-bold text-slate-600">Nonaktif</span>
                </div>
                <h3 class="mt-2.5 text-sm font-bold text-slate-900 group-hover:text-medamber-700">
                  Keterlambatan Izin Operasional 2 Bulan
                </h3>
                <p class="mt-1 text-xs text-slate-500">
                  Izin operasional tertunda 2 bulan pertama: penerimaan omzet terhambat (-85% di bulan 1–2), biaya tetap berjalan.
                </p>
              </button>

              <button id="stressBtnCogs" type="button" class="stress-toggle group flex flex-col justify-between rounded-xl border border-slate-200 bg-slate-50/70 p-4 text-left transition hover:border-amber-500 hover:bg-amber-50/40">
                <div class="flex items-start justify-between gap-2">
                  <span class="rounded-lg bg-amber-100 px-2 py-0.5 text-[11px] font-bold text-medamber-700">Skenario 02</span>
                  <span id="badgeCogs" class="rounded-full bg-slate-200 px-2.5 py-0.5 text-[11px] font-bold text-slate-600">Nonaktif</span>
                </div>
                <h3 class="mt-2.5 text-sm font-bold text-slate-900 group-hover:text-medamber-700">
                  Kenaikan Harga Bahan Baku Obat 20%
                </h3>
                <p class="mt-1 text-xs text-slate-500">
                  Lonjakan biaya bahan baku/pengadaan obat &amp; alkes menaikkan komponen biaya pengadaan sebesar 20%.
                </p>
              </button>

              <button id="stressBtnReceivables" type="button" class="stress-toggle group flex flex-col justify-between rounded-xl border border-slate-200 bg-slate-50/70 p-4 text-left transition hover:border-amber-500 hover:bg-amber-50/40">
                <div class="flex items-start justify-between gap-2">
                  <span class="rounded-lg bg-amber-100 px-2 py-0.5 text-[11px] font-bold text-medamber-700">Skenario 03</span>
                  <span id="badgeReceivables" class="rounded-full bg-slate-200 px-2.5 py-0.5 text-[11px] font-bold text-slate-600">Nonaktif</span>
                </div>
                <h3 class="mt-2.5 text-sm font-bold text-slate-900 group-hover:text-medamber-700">
                  Piutang Klinik Belum Cair
                </h3>
                <p class="mt-1 text-xs text-slate-500">
                  Pencairan tagihan klinik rekanan/klaim melambat sehingga hanya 45% omzet yang masuk menjadi kas bulanan.
                </p>
              </button>

              <button id="resetStressBtn" type="button" class="flex flex-col justify-center rounded-xl border border-dashed border-slate-300 bg-white p-4 text-left transition hover:border-medteal-600 hover:bg-medteal-50/50">
                <div class="flex items-center gap-2 text-sm font-bold text-slate-800">
                  <svg class="h-4 w-4 text-medteal-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path>
                  </svg>
                  <span>Reset Skenario Normal</span>
                </div>
                <p class="mt-1 text-xs text-slate-500">
                  Nonaktifkan semua guncangan darurat dan kembali ke proyeksi arus kas normal.
                </p>
              </button>
            </div>

            <!-- Hasil Analisis Stress Test -->
            <div id="stressResultBox" class="mt-5 rounded-2xl border border-slate-200 bg-slate-50 p-4 sm:p-5">
        <div class="flex flex-col justify-between gap-3 sm:flex-row sm:items-center">
          <div>
            <p class="text-xs font-bold uppercase tracking-wider text-rose-600">
              Mode Normal (Belum Ada Skenario Darurat Aktif)
            </p>
            <p class="mt-1 text-xs text-slate-600 sm:text-sm">
              Aktifkan skenario di atas untuk menguji ketahanan Cash Runway Anda.
            </p>
          </div>
          <div class="shrink-0 rounded-xl border border-slate-200 bg-white px-3.5 py-2.5 text-right">
            <span class="block text-[11px] font-semibold text-slate-400">Runway Stress Test</span>
            <span class="tabular-nums text-base font-extrabold text-rose-600">
              7,9 bln
            </span>
            <span class="tabular-nums block text-[11px] font-medium text-slate-500">
              Perubahan: 0,0 bln
            </span>
          </div>
        </div>

        <div class="mt-3.5 rounded-xl border border-slate-200/80 bg-white p-3 text-xs leading-relaxed text-slate-600">
          <span class="font-bold text-slate-800">Catatan Mitigasi:</span>
          Pertimbangkan pengajuan izin lebih awal, negosiasi termin pembayaran dengan pemasok obat/alkes, serta penyediaan cadangan kas darurat sebelum ekspansi penuh.
        </div>
      </div>

            <!-- Grafik SVG Proyeksi Saldo Kas 12 Bulan -->
            <div class="mt-5 rounded-xl border border-slate-200/80 bg-white p-4">
              <div class="mb-3 flex flex-wrap items-center justify-between gap-2">
                <h3 class="text-sm font-bold text-slate-800">Proyeksi Saldo Kas 12 Bulan: Normal vs. Stress Test</h3>
                <div class="flex items-center gap-4 text-xs font-semibold">
                  <span class="flex items-center gap-1.5 text-medteal-700">
                    <span class="h-2.5 w-2.5 rounded-full bg-medteal-600"></span> Normal
                  </span>
                  <span class="flex items-center gap-1.5 text-medamber-700">
                    <span class="h-2.5 w-2.5 rounded-full bg-medamber-600"></span> Stress Test
                  </span>
                </div>
              </div>
              <div class="w-full overflow-x-auto">
                <svg id="stressChartSvg" viewBox="0 0 640 230" class="h-auto w-full min-w-[320px] select-none" role="img" aria-label="Grafik perbandingan saldo kas normal dan stress test 12 bulan">
        <line x1="64" y1="18" x2="64" y2="198" stroke="#e2e8f0" stroke-width="1"></line>
        <line x1="64" y1="198" x2="620" y2="198" stroke="#cbd5e1" stroke-width="1.2"></line>
        <line x1="64" y1="136.9" x2="620" y2="136.9" stroke="#e11d48" stroke-width="1.2" stroke-dasharray="4 4"></line>
               <text x="58" y="139.9" text-anchor="end" fill="#e11d48" font-size="10" font-weight="700" font-family="Inter, sans-serif">Rp 0</text>
        <text x="58" y="26.0" text-anchor="end" fill="#64748b" font-size="10" font-family="Inter, sans-serif">793jt</text>
        <text x="58" y="198.0" text-anchor="end" fill="#64748b" font-size="10" font-family="Inter, sans-serif">-407jt</text>

        <path d="M 64.0 18.0 L 110.3 33.0 L 156.7 48.0 L 203.0 63.0 L 249.3 78.0 L 295.7 93.0 L 342.0 108.0 L 388.3 123.0 L 434.7 138.0 L 481.0 153.0 L 527.3 168.0 L 573.7 183.0 L 620.0 198.0" fill="none" stroke="#0d9488" stroke-width="2.8" stroke-linecap="round" stroke-linejoin="round"></path>
        <path d="M 64.0 18.0 L 110.3 33.0 L 156.7 48.0 L 203.0 63.0 L 249.3 78.0 L 295.7 93.0 L 342.0 108.0 L 388.3 123.0 L 434.7 138.0 L 481.0 153.0 L 527.3 168.0 L 573.7 183.0 L 620.0 198.0" fill="none" stroke="#d97706" stroke-width="2.8" stroke-dasharray="5 4" stroke-linecap="round" stroke-linejoin="round"></path>

        
          <text x="64.0" y="222" text-anchor="middle" fill="#64748b" font-size="11" font-family="Inter, sans-serif">
            Bln 0
          </text>
        
          <text x="156.7" y="222" text-anchor="middle" fill="#64748b" font-size="11" font-family="Inter, sans-serif">
            Bln 2
          </text>
        
          <text x="249.3" y="222" text-anchor="middle" fill="#64748b" font-size="11" font-family="Inter, sans-serif">
            Bln 4
          </text>
        
          <text x="342.0" y="222" text-anchor="middle" fill="#64748b" font-size="11" font-family="Inter, sans-serif">
            Bln 6
          </text>
        
          <text x="434.7" y="222" text-anchor="middle" fill="#64748b" font-size="11" font-family="Inter, sans-serif">
            Bln 8
          </text>
        
          <text x="527.3" y="222" text-anchor="middle" fill="#64748b" font-size="11" font-family="Inter, sans-serif">
            Bln 10
          </text>
        
          <text x="620.0" y="222" text-anchor="middle" fill="#64748b" font-size="11" font-family="Inter, sans-serif">
            Bln 12
          </text>
        
      </svg>
              </div>
            </div>
          </div>
        </div>

        <!-- ========================================================= -->
        <!-- TAB 4: GENERATOR ONE-PAGER PITCH                          -->
        <!-- ========================================================= -->
        <div id="tab-pitch" class="tab-panel hidden animate-fade-in space-y-6">
          <div class="rounded-2xl border border-slate-200/80 bg-white p-5 shadow-sm sm:p-6">
            <div class="flex flex-col justify-between gap-3 border-b border-slate-100 pb-4 sm:flex-row sm:items-center">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-medteal-600">Tahap 04 • Ringkasan Proposal</span>
                <h2 class="mt-0.5 text-lg font-bold text-slate-900 sm:text-xl">Generator One-Pager Investor</h2>
              </div>
              <div class="flex flex-wrap items-center gap-2">
                <button id="copyShareLinkBtn" type="button" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs font-bold text-slate-700 shadow-2xs transition hover:bg-slate-50">
                  Salin Tautan Share
                </button>
                <button id="shareWhatsAppBtn" type="button" class="rounded-xl border border-medteal-600/30 bg-medteal-50 px-3 py-2 text-xs font-bold text-medteal-700 shadow-2xs transition hover:bg-medteal-600 hover:text-white">
                  Share WhatsApp
                </button>
                <button id="copySummaryBtn" type="button" class="rounded-xl border border-slate-200 bg-white px-3.5 py-2 text-xs font-bold text-slate-700 shadow-2xs transition hover:bg-slate-50">
                  Salin Ringkasan
                </button>
                <button id="printPdfBtn" type="button" class="inline-flex items-center gap-1.5 rounded-xl bg-slate-900 px-4 py-2 text-xs font-bold text-white shadow-sm transition hover:bg-medteal-700">
                  <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"></path>
                  </svg>
                  <span>Cetak / Simpan PDF</span>
                </button>
              </div>
            </div>

            <!-- Elevator Pitch 60 Detik -->
            <div class="mt-4 rounded-xl border border-slate-200/80 bg-slate-50/70 p-4">
              <div class="flex items-center justify-between gap-2">
                <label for="elevatorPitchInput" class="text-xs font-bold uppercase tracking-wider text-slate-700">
                  Elevator Pitch 60 Detik (Dapat Diedit)
                </label>
                <button id="autoGeneratePitchBtn" type="button" class="text-xs font-semibold text-medteal-700 hover:underline">
                  Susun Ulang Otomatis
                </button>
              </div>
              <textarea id="elevatorPitchInput" rows="3" class="pitch-editor mt-2 w-full rounded-xl border border-slate-200 bg-white p-3 text-xs leading-relaxed text-slate-700 focus:border-medteal-600 focus:outline-none focus:ring-2 focus:ring-medteal-600/20 sm:text-sm"></textarea>
            </div>
          </div>

          <!-- Kartu Proposal One-Pager 1 Halaman -->
          <div id="onePagerCard" class="print-only-container rounded-2xl border border-slate-200 bg-white p-6 shadow-md">
            <div class="flex flex-col justify-between gap-3 border-b-2 border-medteal-600 pb-4 sm:flex-row sm:items-end">
              <div>
                <span class="inline-block rounded-md bg-medteal-50 px-2 py-0.5 text-[11px] font-bold uppercase tracking-wider text-medteal-700">
                  Investor One-Pager • Kesehatan &amp; Farmasi
                </span>
                <h3 id="opBusinessName" class="mt-1 text-xl font-extrabold text-slate-900 sm:text-2xl">Apotek Sehat Prima</h3>
                <p id="opCategoryLabel" class="text-xs font-medium text-slate-500">Profil Usaha: Apotek &amp; Layanan Farmasi • Kerangka Pendanaan Bab 10</p>
              </div>
              <div class="text-left sm:text-right">
                <p class="text-[11px] font-semibold uppercase tracking-wider text-slate-400">Estimasi Runway</p>
                <p id="opRunwayBadge" class="tabular-nums text-sm font-extrabold text-medteal-700">7,9 Bulan</p>
              </div>
            </div>

            <!-- Metrik Kunci Proposal -->
            <div class="mt-4 grid grid-cols-2 gap-3 sm:grid-cols-4">
              <div class="print-card rounded-xl border border-slate-100 bg-slate-50 p-3">
                <p class="text-[11px] font-semibold text-slate-500">Modal Efektif</p>
                <p id="opModal" class="tabular-nums mt-0.5 text-sm font-extrabold text-slate-900">Rp 792.500.000</p>
              </div>
              <div class="print-card rounded-xl border border-slate-100 bg-slate-50 p-3">
                <p class="text-[11px] font-semibold text-slate-500">Biaya / Bulan</p>
                <p id="opOpex" class="tabular-nums mt-0.5 text-sm font-extrabold text-slate-900">Rp 95.000.000</p>
              </div>
              <div class="print-card rounded-xl border border-slate-100 bg-slate-50 p-3">
                <p class="text-[11px] font-semibold text-slate-500">Target Omzet / Bln</p>
                <p id="opRevenue" class="tabular-nums mt-0.5 text-sm font-extrabold text-medteal-700">Rp 145.000.000</p>
              </div>
              <div class="print-card rounded-xl border border-slate-100 bg-slate-50 p-3">
                <p class="text-[11px] font-semibold text-slate-500">Saham Pendiri</p>
                <p id="opFounderEquity" class="tabular-nums mt-0.5 text-sm font-extrabold text-medamber-600">100%</p>
              </div>
            </div>

            <!-- Ringkasan Pitch -->
            <div class="print-card mt-4 rounded-xl border border-slate-100 bg-slate-50/70 p-3.5">
              <p class="text-[11px] font-bold uppercase tracking-wider text-slate-500">Elevator Pitch 60 Detik</p>
              <p id="opPitchPreview" class="mt-1 text-xs leading-relaxed text-slate-700">Apotek Sehat Prima menyediakan layanan peracikan obat cepat, konsultasi apoteker, dan ketersediaan obat kronis terjamin bagi warga sekitar. Dukungan pendanaan terarah mempercepat kelengkapan izin SIA/SIPA, penguatan stok obat inti, dan pencapaian arus kas positif berkelanjutan.</p>
            </div>

            <!-- Deal Terpilih & Hasil Stress Test -->
            <div class="mt-4 grid grid-cols-1 gap-3 sm:grid-cols-2">
              <div class="print-card rounded-xl border border-medteal-200/80 bg-medteal-50/40 p-3.5">
                <p class="text-[11px] font-bold uppercase tracking-wider text-medteal-700">Strategi Pendanaan Terpilih</p>
                <p id="opSelectedDealName" class="mt-1 text-sm font-extrabold text-slate-900">Bootstrapping &amp; Vendor Credit Alkes</p>
                <p id="opSelectedDealDetail" class="mt-1 text-xs leading-relaxed text-slate-600">Dukungan dana +Rp 142.500.000, komitmen/cicilan Rp 31.350.000/bln, sisa saham pendiri 100%.</p>
              </div>
              <div class="print-card rounded-xl border border-amber-200/80 bg-amber-50/40 p-3.5">
                <p class="text-[11px] font-bold uppercase tracking-wider text-medamber-700">Ketahanan Stress Test Arus Kas</p>
                <p id="opStressSummaryTitle" class="mt-1 text-sm font-extrabold text-slate-900">Belum Ada Skenario Darurat Aktif</p>
                <p id="opStressSummaryDetail" class="mt-1 text-xs leading-relaxed text-slate-600">Estimasi runway 12 bulan normal: 7,9 bulan.</p>
              </div>
            </div>

            <div class="mt-4 flex flex-wrap items-center justify-between gap-2 border-t border-slate-100 pt-3 text-[11px] text-slate-400">
              <span>MedFund Studio • Berbasis Barringer &amp; Ireland Chapter 10</span>
              <span id="opGeneratedDate" class="tabular-nums">Diperbarui: 14 Desember 2026</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Kolom Kanan (5/12 di desktop): Panel Ringkasan Visual Persisten -->
      <aside class="lg:sticky lg:top-24 lg:col-span-5" aria-label="Ringkasan visual keuangan real-time">
        <div class="rounded-2xl border border-slate-200/90 bg-white p-5 shadow-md sm:p-6">
          <div class="flex items-start justify-between gap-3 border-b border-slate-100 pb-4">
            <div>
              <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Ringkasan Real-Time</span>
              <h2 id="summaryProfileTitle" class="text-base font-extrabold text-slate-900 sm:text-lg">Apotek Sehat Prima</h2>
            </div>
            <span id="cashHealthBadge" class="inline-flex shrink-0 items-center gap-1.5 rounded-full px-3 py-1 text-xs font-bold ring-1 ring-inset bg-rose-50 text-rose-700 ring-rose-600/20"><span class="h-2 w-2 rounded-full bg-rose-600"></span>Kritis</span>
          </div>

          <!-- Metrik Utama Runway & Kepemilikan -->
          <div class="mt-4 grid grid-cols-2 gap-3">
            <div class="rounded-xl border border-slate-100 bg-gradient-to-br from-slate-50 to-medteal-50/40 p-3.5">
              <p class="text-[11px] font-semibold text-slate-500">Estimasi Cash Runway</p>
              <p id="summaryRunway" class="tabular-nums mt-1 text-xl font-extrabold text-medteal-700 sm:text-2xl">7,9 bln</p>
              <p id="summaryRunwayNote" class="mt-0.5 text-[11px] text-slate-500">Deal: Bootstrapping</p>
            </div>

            <div class="rounded-xl border border-slate-100 bg-gradient-to-br from-slate-50 to-amber-50/40 p-3.5">
              <p class="text-[11px] font-semibold text-slate-500">Sisa Saham Pendiri</p>
              <p id="summaryFounderEquity" class="tabular-nums mt-1 text-xl font-extrabold text-slate-900 sm:text-2xl">100%</p>
              <p id="summaryInvestorEquity" class="mt-0.5 text-[11px] text-slate-500">0% dilusi saham</p>
            </div>
          </div>

          <!-- Rincian Keuangan & Break-Even -->
          <dl class="mt-4 space-y-2.5 border-t border-slate-100 pt-4 text-xs sm:text-sm">
            <div class="flex items-center justify-between gap-2">
              <dt class="text-slate-500">Modal Efektif Tersedia</dt>
              <dd id="summaryModal" class="tabular-nums font-bold text-slate-900">Rp 792.500.000</dd>
            </div>
            <div class="flex items-center justify-between gap-2">
              <dt class="text-slate-500">Biaya Operasional (OpEx) / Bln</dt>
              <dd id="summaryOpex" class="tabular-nums font-semibold text-slate-700">Rp 95.000.000</dd>
            </div>
            <div class="flex items-center justify-between gap-2">
              <dt class="text-slate-500">Laba Kotor Efektif / Bln</dt>
              <dd id="summaryGrossProfit" class="tabular-nums font-semibold text-medteal-700">Rp 26.390.000</dd>
            </div>
            <div class="flex items-center justify-between gap-2">
              <dt class="text-slate-500">Net Burn / Cash Flow / Bln</dt>
              <dd id="summaryNetBurn" class="tabular-nums font-bold text-slate-900">Burn Rp 99.960.000/bln</dd>
            </div>
            <div class="flex items-center justify-between gap-2">
              <dt class="text-slate-500">Target Omzet Break-Even</dt>
              <dd id="summaryBreakEven" class="tabular-nums font-semibold text-slate-700">Rp 451.250.000/bln</dd>
            </div>
            <div class="flex items-center justify-between gap-2 rounded-lg bg-slate-50 px-2.5 py-2">
              <dt class="font-medium text-slate-700">
                Deal: <span id="summarySelectedDealName" class="font-bold text-medteal-700">Bootstrapping &amp; Vendor Credit Alkes</span>
              </dt>
              <dd id="summaryInstallment" class="tabular-nums text-xs font-bold text-medamber-700">Komitmen Rp 31.350.000/bln</dd>
            </div>
          </dl>

          <!-- Indikator Visual Bantalan Kas vs 6 Bulan Burn -->
          <div class="mt-4 border-t border-slate-100 pt-4">
            <div class="mb-2 flex items-center justify-between text-xs">
              <span class="font-bold text-slate-700">Bantalan Kas vs. Kebutuhan 6 Bulan</span>
              <span id="bufferRatioLabel" class="tabular-nums font-semibold text-slate-500">100% dari 6 bln burn</span>
            </div>
            <svg id="runwayGaugeSvg" viewBox="0 0 400 72" class="h-auto w-full select-none" role="img" aria-label="Indikator visual kecukupan kas terhadap burn rate 6 bulan">
        <rect x="8" y="14" width="384" height="18" rx="9" fill="#e2e8f0"></rect>
        <rect x="8" y="14" width="384" height="18" rx="9" fill="#0d9488"></rect>
        <text x="8" y="54" fill="#64748b" font-size="11" font-family="Inter, sans-serif" font-weight="600">
          Kas Efektif: Rp 792.500.000
        </text>
        <text x="392" y="54" text-anchor="end" fill="#64748b" font-size="11" font-family="Inter, sans-serif" font-weight="600">
          6 Bln Burn: Rp 599.760.000
        </text>
      </svg>
          </div>

          <!-- Tombol Navigasi Cepat & Berbagi -->
          <div class="mt-4 flex flex-col gap-2 border-t border-slate-100 pt-4">
            <button id="quickNextTabBtn" type="button" class="w-full rounded-xl bg-medteal-600 px-4 py-2.5 text-xs font-bold text-white shadow-sm transition hover:bg-medteal-700 sm:text-sm" data-target-tab="tab-dealroom">Lanjut ke Ruang Negosiasi (Deal Room) →</button>
            <div class="grid grid-cols-2 gap-2">
              <button id="panelShareBtn" type="button" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-bold text-slate-700 transition hover:border-medteal-600 hover:bg-medteal-50 hover:text-medteal-700">
                Bagikan Simulasi
              </button>
              <button id="panelCopyHtmlBtn" type="button" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-2 text-xs font-bold text-slate-700 transition hover:border-slate-800 hover:bg-slate-900 hover:text-white">
                Salin HTML Lengkap
              </button>
            </div>
          </div>
        </div>
      </aside>
    </div>
  </main>

  <script>
    /**
     * ============================================================================
     * MEDFUND STUDIO: INTERACTIVE FUNDING & DEAL ROOM
     * Aplikasi web interaktif berbasis Chapter 10 (Barringer & Ireland)
     * khusus untuk sektor Kesehatan & Farmasi.
     * ============================================================================
     */

    const PRESETS = {
      apotek: {
        key: 'apotek',
        label: 'Apotek & Layanan Farmasi',
        businessName: 'Apotek Sehat Prima',
        modal: 650000000,
        opex: 95000000,
        revenue: 145000000,
        equity: 12,
        margin: 28,
        ramp: 65,
        pitch:
          'Apotek Sehat Prima menyediakan layanan peracikan obat cepat, konsultasi apoteker, dan ketersediaan obat kronis terjamin bagi warga sekitar. Dukungan pendanaan terarah mempercepat kelengkapan izin SIA/SIPA, penguatan stok obat inti, dan pencapaian arus kas positif berkelanjutan.'
      },
      klinik: {
        key: 'klinik',
        label: 'Klinik Pratama & Diagnostik',
        businessName: 'Klinik Pratama Mitra Husada',
        modal: 1650000000,
        opex: 240000000,
        revenue: 320000000,
        equity: 20,
        margin: 45,
        ramp: 55,
        pitch:
          'Klinik Pratama Mitra Husada mengintegrasikan layanan dokter umum, pemeriksaan penunjang dasar, dan pencatatan medis digital. Pendanaan awal membantu penyelesaian izin operasional, pengadaan alat medis esensial, serta akuisisi pasien keluarga dan korporasi.'
      },
      healthtech: {
        key: 'healthtech',
        label: 'Healthtech / Distribusi Alkes',
        businessName: 'MediChain Nusantara',
        modal: 1200000000,
        opex: 185000000,
        revenue: 260000000,
        equity: 18,
        margin: 34,
        ramp: 60,
        pitch:
          'MediChain Nusantara mempermudah apotek dan fasilitas kesehatan memperoleh obat serta alat kesehatan terverifikasi dengan rantai pasok yang transparan. Pendanaan ini memperluas kapasitas inventori, mempercepat perputaran stok, dan memperkuat ketahanan arus kas.'
      }
    };

    const state = {
      activeTab: 'tab-lab',
      presetKey: 'apotek',
      businessName: PRESETS.apotek.businessName,
      modal: PRESETS.apotek.modal,
      opex: PRESETS.apotek.opex,
      revenue: PRESETS.apotek.revenue,
      equity: PRESETS.apotek.equity,
      margin: PRESETS.apotek.margin,
      ramp: PRESETS.apotek.ramp,
      pitch: PRESETS.apotek.pitch,
      pitchCustomized: false,
      simulatedDealId: 'angel',
      selectedDealId: 'bootstrap',
      stress: {
        permitDelay: false,
        cogsSpike: false,
        slowReceivables: false
      }
    };

    const dom = {};

    function formatIDR(value) {
      const num = Number.isFinite(value) ? Math.round(value) : 0;
      const sign = num < 0 ? '-' : '';
      return sign + 'Rp ' + Math.abs(num).toLocaleString('id-ID');
    }

    function formatNumberID(value) {
      const num = Number.isFinite(value) ? Math.round(value) : 0;
      return num.toLocaleString('id-ID');
    }

    function parseNumericInput(str) {
      const cleaned = String(str || '').replace(/[^\d-]/g, '');
      const parsed = parseInt(cleaned, 10);
      return Number.isNaN(parsed) ? 0 : parsed;
    }

    let toastTimeout = null;
    function showToast(message) {
      if (!dom.toastMessage || !dom.toastText) return;
      dom.toastText.textContent = message;
      dom.toastMessage.classList.remove('hidden');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        dom.toastMessage.classList.add('hidden');
      }, 2800);
    }

    /**
     * Menghitung metrik dasar keuangan (baseline)
     */
    function calculateBaselineMetrics() {
      const effectiveRevenue = state.revenue * (state.ramp / 100);
      const grossProfit = effectiveRevenue * (state.margin / 100);
      // Net burn positif = defisit/pengurangan kas per bulan; negatif = surplus kas per bulan
      const netBurn = state.opex - grossProfit;
      const founderEquity = Math.max(51, 100 - state.equity);
      const marginDecimal = Math.max(0.05, state.margin / 100);
      const breakEvenRevenue = state.opex / marginDecimal;

      let runwayMonths;
      if (netBurn <= 0) {
        runwayMonths = 36;
      } else {
        runwayMonths = Math.max(0, state.modal / netBurn);
      }

      return {
        effectiveRevenue,
        grossProfit,
        netBurn,
        founderEquity,
        breakEvenRevenue,
        runwayMonths
      };
    }

    /**
     * Menghasilkan 4 kartu penawaran pendanaan berbasis Bab 10 (Barringer & Ireland)
     */
    function generateDealOffers(metrics) {
      const userEquityShare = Math.max(5, state.equity);
      const userEquityRatio = userEquityShare / 100;

      // 1. Bootstrapping & Vendor Credit Alkes
      const vendorCreditAdd = Math.round(Math.min(state.modal * 0.35, state.opex * 1.5));
      const bootstrapInstallment = Math.round(vendorCreditAdd * 0.22);
      const bootstrapNewModal = state.modal + vendorCreditAdd;
      const bootstrapBurn = metrics.netBurn + bootstrapInstallment;
      const bootstrapRunway = bootstrapBurn <= 0 ? 36 : Math.max(0, bootstrapNewModal / bootstrapBurn);

      // 2. Pinjaman Pemerintah / KUR Kesehatan
      const kurLoanAdd = Math.round(Math.min(Math.max(250000000, state.modal * 0.6), 1500000000));
      const kurMonthlyInstallment = Math.round((kurLoanAdd / 36) + (kurLoanAdd * 0.0055));
      const kurNewModal = state.modal + kurLoanAdd;
      const kurBurn = metrics.netBurn + kurMonthlyInstallment;
      const kurRunway = kurBurn <= 0 ? 36 : Math.max(0, kurNewModal / kurBurn);

      // 3. Angel Investor (Dokter / Praktisi)
      const impliedValuation = Math.max(1200000000, state.opex * 14);
      const angelInjection = Math.round(impliedValuation * userEquityRatio);
      const angelEquityOffered = userEquityShare;
      const angelFounderKeep = 100 - angelEquityOffered;
      const angelNewModal = state.modal + angelInjection;
      const angelRunway = metrics.netBurn <= 0 ? 36 : Math.max(0, angelNewModal / metrics.netBurn);

      // 4. Crowdfunding Kesehatan
      const crowdEquityOffered = Math.max(4, Math.min(25, Math.round(userEquityShare * 0.75)));
      const crowdFounderKeep = 100 - crowdEquityOffered;
      const crowdGrossTarget = Math.round(Math.min(Math.max(180000000, state.modal * 0.45), 900000000));
      const crowdNetInjection = Math.round(crowdGrossTarget * 0.93);
      const crowdMilestoneShare = Math.round(crowdNetInjection * 0.04);
      const crowdNewModal = state.modal + crowdNetInjection;
      const crowdBurn = metrics.netBurn + crowdMilestoneShare;
      const crowdRunway = crowdBurn <= 0 ? 36 : Math.max(0, crowdNewModal / crowdBurn);

      return [
        {
          id: 'bootstrap',
          tag: 'Bab 10 • Bootstrapping & Kredit Vendor',
          title: 'Bootstrapping & Vendor Credit Alkes',
          subtitle: 'Tempo pembayaran PBF/distributor alkes & obat plus efisiensi kas internal.',
          addedCapital: vendorCreditAdd,
          monthlyCommitment: bootstrapInstallment,
          founderEquity: 100,
          equityOffered: 0,
          newRunway: bootstrapRunway,
          pros: [
            'Kepemilikan saham pendiri tetap 100% tanpa dilusi ekuitas.',
            'Mempercepat pengadaan stok obat/alkes melalui tempo vendor.'
          ],
          cons: [
            'Perputaran stok harus dijaga agar jatuh tempo tagihan tidak menekan kas.',
            'Batas kredit vendor bergantung pada negosiasi dan rekam jejak pembayaran.'
          ],
          terms: 'Termin TOP 30–45 hari pada faktur terpilih, kedisiplinan jadwal pelunasan, dan kontrol stok slow-moving.'
        },
        {
          id: 'kur',
          tag: 'Bab 10 • Debt Financing',
          title: 'Pinjaman Pemerintah / KUR Kesehatan',
          subtitle: 'Pembiayaan pinjaman bersubsidi/terjangkau untuk modal kerja & fasilitas.',
          addedCapital: kurLoanAdd,
          monthlyCommitment: kurMonthlyInstallment,
          founderEquity: 100,
          equityOffered: 0,
          newRunway: kurRunway,
          pros: [
            'Tidak melepas ekuitas; 100% saham tetap dimiliki pendiri.',
            'Biaya bunga relatif kompetitif dibanding kredit komersial standar.'
          ],
          cons: [
            'Menambah cicilan bulanan tetap terlepas dari fluktuasi omzet awal.',
            'Memerlukan kelengkapan izin usaha kesehatan serta dokumen administrasi kredit.'
          ],
          terms: 'Simulasi tenor 36 bulan dengan cicilan tetap bulanan, legalitas usaha lengkap, dan pelaporan keuangan berkala.'
        },
        {
          id: 'angel',
          tag: 'Bab 10 • Equity / Smart Money',
          title: 'Angel Investor (Dokter / Praktisi)',
          subtitle: 'Modal ekuitas dari praktisi/dokter senior beserta jejaring klinis.',
          addedCapital: angelInjection,
          monthlyCommitment: 0,
          founderEquity: angelFounderKeep,
          equityOffered: angelEquityOffered,
          newRunway: angelRunway,
          pros: [
            'Tanpa beban cicilan bulanan tetap sehingga arus kas awal lebih fleksibel.',
            'Mendapat smart money: jejaring rujukan, kredibilitas medis, dan bimbingan.'
          ],
          cons: [
            'Saham pendiri terdilusi sebesar ' + angelEquityOffered + '%.',
            'Membutuhkan keselarasan target pertumbuhan dan tata kelola pelaporan.'
          ],
          terms: 'Pelepasan ' + angelEquityOffered + '% saham, pencapaian milestone ekspansi layanan, dan advisory klinis.'
        },
        {
          id: 'crowdfunding',
          tag: 'Bab 10 • Community / Alternative',
          title: 'Crowdfunding Kesehatan',
          subtitle: 'Pendanaan kolektif dari komunitas, pasien, atau pendukung misi kesehatan.',
          addedCapital: crowdNetInjection,
          monthlyCommitment: crowdMilestoneShare,
          founderEquity: crowdFounderKeep,
          equityOffered: crowdEquityOffered,
          newRunway: crowdRunway,
          pros: [
            'Membangun kedekatan komunitas & validasi pasar sejak awal.',
            'Memperkuat visibilitas publik sebelum ekspansi layanan.'
          ],
          cons: [
            'Ada potongan biaya kampanye serta komitmen pemenuhan milestone/reward.',
            'Memerlukan komunikasi rutin dan transparansi progres kepada pendukung.'
          ],
          terms: 'Pendanaan kolektif (' + crowdEquityOffered + '% porsi ekuitas simulasi), laporan milestone rutin, dan transparansi dana.'
        }
      ];
    }

    /**
     * Menghitung proyeksi arus kas 12 bulan untuk skenario Normal vs Stress Test
     */
    function calculateStressProjection(selectedDeal) {
      const months = 12;
      const baseRevenue = state.revenue * (state.ramp / 100);
      const baseGrossProfit = baseRevenue * (state.margin / 100);
      const dealExtraCapital = selectedDeal ? selectedDeal.addedCapital : 0;
      const dealMonthlyCost = selectedDeal ? selectedDeal.monthlyCommitment : 0;
      const startingCash = state.modal + dealExtraCapital;

      let normalCash = startingCash;
      const normalSeries = [normalCash];
      let normalDeficitMonth = null;

      for (let m = 1; m <= months; m++) {
        normalCash += baseGrossProfit - state.opex - dealMonthlyCost;
        normalSeries.push(normalCash);
        if (normalCash < 0 && normalDeficitMonth === null) {
          normalDeficitMonth = m;
        }
      }

      let stressCash = startingCash;
      const stressSeries = [stressCash];
      let stressDeficitMonth = null;

      const cogsMultiplier = state.stress.cogsSpike ? 1.2 : 1.0;
      const collectionFactor = state.stress.slowReceivables ? 0.45 : 1.0;

      for (let m = 1; m <= months; m++) {
        // Keterlambatan izin operasional 2 bulan menekan penerimaan omzet pada bulan ke-1 dan ke-2
        const permitFactor = state.stress.permitDelay && m <= 2 ? 0.15 : 1.0;
        const stressedRevenue = baseRevenue * permitFactor * collectionFactor;
        const stressedGrossProfit = stressedRevenue * (state.margin / 100);

        // Kenaikan harga bahan baku obat 20% menaikkan porsi biaya pengadaan/stok (65% OpEx)
        const variableOrStockOpex = state.opex * 0.65 * cogsMultiplier;
        const fixedOpex = state.opex * 0.35;
        const stressedOpex = variableOrStockOpex + fixedOpex;

        stressCash += stressedGrossProfit - stressedOpex - dealMonthlyCost;
        stressSeries.push(stressCash);

        if (stressCash < 0 && stressDeficitMonth === null) {
          stressDeficitMonth = m;
        }
      }

      const estimateRunwayFromSeries = (series) => {
        for (let i = 1; i < series.length; i++) {
          if (series[i] < 0) {
            const prev = series[i - 1];
            const curr = series[i];
            const diff = prev - curr;
            const fraction = diff > 0 ? Math.max(0, prev / diff) : 0;
            return Number(((i - 1) + fraction).toFixed(1));
          }
        }
        const lastDiff = series[months - 1] - series[months];
        if (lastDiff > 0 && series[months] > 0) {
          return Number((months + series[months] / lastDiff).toFixed(1));
        }
        return 12;
      };

      const normalRunwayEst = estimateRunwayFromSeries(normalSeries);
      const stressRunwayEst = estimateRunwayFromSeries(stressSeries);
      const anyStressActive =
        state.stress.permitDelay || state.stress.cogsSpike || state.stress.slowReceivables;

      return {
        anyStressActive,
        normalSeries,
        stressSeries,
        normalRunwayEst,
        stressRunwayEst,
        runwayDelta: Number((stressRunwayEst - normalRunwayEst).toFixed(1)),
        stressDeficitMonth,
        normalDeficitMonth,
        finalStressCash: stressSeries[months],
        finalNormalCash: normalSeries[months]
      };
    }

    function renderSummaryPanel(metrics, deals, stressData) {
      const preset = PRESETS[state.presetKey] || PRESETS.apotek;
      const selectedDeal = deals.find((d) => d.id === state.selectedDealId) || deals[0];

      const effectiveModal = state.modal + (selectedDeal ? selectedDeal.addedCapital : 0);
      const effectiveBurnWithDeal =
        metrics.netBurn + (selectedDeal ? selectedDeal.monthlyCommitment : 0);

      const dealAdjustedRunway =
        effectiveBurnWithDeal <= 0 ? 36 : Math.max(0, effectiveModal / effectiveBurnWithDeal);

      const displayRunway = stressData.anyStressActive
        ? stressData.stressRunwayEst
        : dealAdjustedRunway;

      let statusLabel = 'Aman';
      let badgeClasses = 'bg-medteal-50 text-medteal-700 ring-medteal-600/20';
      let dotClass = 'bg-medteal-600';

      if (stressData.stressDeficitMonth !== null || displayRunway < 3.5) {
        statusLabel = 'Kritis';
        badgeClasses = 'bg-rose-50 text-rose-700 ring-rose-600/20';
        dotClass = 'bg-rose-600';
      } else if (displayRunway < 7 || stressData.anyStressActive) {
        statusLabel = 'Waspada';
        badgeClasses = 'bg-amber-50 text-medamber-700 ring-amber-600/25';
        dotClass = 'bg-medamber-600';
      }

      const finalFounderEquity = selectedDeal ? selectedDeal.founderEquity : metrics.founderEquity;
      const finalOfferedEquity = selectedDeal ? selectedDeal.equityOffered : state.equity;

      dom.summaryProfileTitle.textContent = state.businessName || preset.label;
      dom.cashHealthBadge.className = `inline-flex shrink-0 items-center gap-1.5 rounded-full px-3 py-1 text-xs font-bold ring-1 ring-inset ${badgeClasses}`;
      dom.cashHealthBadge.innerHTML = `<span class="h-2 w-2 rounded-full ${dotClass}"></span>${statusLabel}`;

      dom.summaryRunway.textContent =
        displayRunway >= 24 ? '24+ bln' : `${displayRunway.toFixed(1).replace('.', ',')} bln`;
      dom.summaryRunwayNote.textContent = stressData.anyStressActive
        ? 'Termasuk Stress Test aktif'
        : `Deal: ${selectedDeal.title.split(' ')[0]}`;

      dom.summaryFounderEquity.textContent = `${finalFounderEquity}%`;
      dom.summaryInvestorEquity.textContent =
        finalOfferedEquity > 0 ? `Ditawarkan: ${finalOfferedEquity}%` : '0% dilusi saham';

      dom.summaryModal.textContent = formatIDR(effectiveModal);
      dom.summaryOpex.textContent = formatIDR(state.opex);
      dom.summaryGrossProfit.textContent = formatIDR(metrics.grossProfit);

      if (effectiveBurnWithDeal <= 0) {
        dom.summaryNetBurn.textContent = `Surplus ${formatIDR(Math.abs(effectiveBurnWithDeal))}/bln`;
        dom.summaryNetBurn.className = 'tabular-nums font-bold text-medteal-700';
      } else {
        dom.summaryNetBurn.textContent = `Burn ${formatIDR(effectiveBurnWithDeal)}/bln`;
        dom.summaryNetBurn.className = 'tabular-nums font-bold text-slate-900';
      }

      const adjustedBreakEven =
        (state.opex + (selectedDeal ? selectedDeal.monthlyCommitment : 0)) /
        Math.max(0.05, state.margin / 100);
      dom.summaryBreakEven.textContent = `${formatIDR(adjustedBreakEven)}/bln`;

      dom.summarySelectedDealName.textContent = selectedDeal.title;
      dom.summaryInstallment.textContent =
        selectedDeal.monthlyCommitment > 0
          ? `Komitmen ${formatIDR(selectedDeal.monthlyCommitment)}/bln`
          : 'Komitmen Rp 0/bln';

      const sixMonthNeed = Math.max(1, Math.max(0, effectiveBurnWithDeal) * 6);
      const ratioPct = effectiveBurnWithDeal <= 0
        ? 100
        : Math.min(100, Math.round((effectiveModal / sixMonthNeed) * 100));

      dom.bufferRatioLabel.textContent =
        effectiveBurnWithDeal <= 0 ? 'Arus Kas Surplus' : `${ratioPct}% dari 6 bln burn`;

      const barFillColor =
        ratioPct >= 80 ? '#0d9488' : ratioPct >= 45 ? '#d97706' : '#e11d48';
      const fillWidth = Math.max(8, Math.round((ratioPct / 100) * 384));

      dom.runwayGaugeSvg.innerHTML = `
        <rect x="8" y="14" width="384" height="18" rx="9" fill="#e2e8f0" />
        <rect x="8" y="14" width="${fillWidth}" height="18" rx="9" fill="${barFillColor}" />
        <text x="8" y="54" fill="#64748b" font-size="11" font-family="Inter, sans-serif" font-weight="600">
          Kas Efektif: ${formatIDR(effectiveModal)}
        </text>
        <text x="392" y="54" text-anchor="end" fill="#64748b" font-size="11" font-family="Inter, sans-serif" font-weight="600">
          6 Bln Burn: ${effectiveBurnWithDeal <= 0 ? 'Mandiri' : formatIDR(sixMonthNeed)}
        </text>
      `;
    }

    function renderDealRoom(deals) {
      dom.dealCardsGrid.innerHTML = deals
        .map((deal) => {
          const isSimulated = state.simulatedDealId === deal.id;
          const isSelected = state.selectedDealId === deal.id;

          return `
            <article class="flex flex-col justify-between rounded-2xl border ${
              isSimulated
                ? 'border-medteal-600 bg-medteal-50/30 ring-2 ring-medteal-600/20'
                : 'border-slate-200 bg-white hover:border-slate-300'
            } p-4 shadow-2xs transition">
              <div>
                <div class="flex flex-wrap items-center justify-between gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-[11px] font-bold text-slate-700">
                    ${deal.tag}
                  </span>
                  ${
                    isSelected
                      ? '<span class="rounded-full bg-medteal-600 px-2.5 py-0.5 text-[11px] font-bold text-white">Terpilih</span>'
                      : ''
                  }
                </div>

                <h3 class="mt-2.5 text-base font-extrabold text-slate-900">${deal.title}</h3>
                <p class="mt-1 text-xs leading-relaxed text-slate-500">${deal.subtitle}</p>

                <div class="mt-3.5 grid grid-cols-2 gap-2 rounded-xl bg-slate-50 p-3 text-xs">
                  <div>
                    <span class="text-[11px] text-slate-400">Dukungan Dana</span>
                    <p class="tabular-nums font-bold text-medteal-700">+${formatIDR(deal.addedCapital)}</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Cicilan / Bln</span>
                    <p class="tabular-nums font-bold text-slate-800">${formatIDR(deal.monthlyCommitment)}</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Sisa Saham Pendiri</span>
                    <p class="tabular-nums font-bold text-slate-900">${deal.founderEquity}%</p>
                  </div>
                  <div>
                    <span class="text-[11px] text-slate-400">Runway Baru</span>
                    <p class="tabular-nums font-bold text-medamber-700">${
                      deal.newRunway >= 24 ? '24+ bln' : `${deal.newRunway.toFixed(1).replace('.', ',')} bln`
                    }</p>
                  </div>
                </div>
              </div>

              <div class="mt-4 flex items-center gap-2">
                <button
                  type="button"
                  data-sim-deal="${deal.id}"
                  class="sim-deal-btn flex-1 rounded-xl border ${
                    isSimulated
                      ? 'border-medteal-700 bg-medteal-700 text-white'
                      : 'border-slate-200 bg-white text-slate-800 hover:border-medteal-600 hover:text-medteal-700'
                  } px-3 py-2 text-xs font-bold transition"
                >
                  Simulasikan Deal
                </button>
                <button
                  type="button"
                  data-pick-deal="${deal.id}"
                  class="pick-deal-btn rounded-xl ${
                    isSelected
                      ? 'bg-slate-900 text-white'
                      : 'bg-slate-100 text-slate-700 hover:bg-slate-200'
                  } px-3 py-2 text-xs font-bold transition"
                >
                  ${isSelected ? 'Aktif' : 'Pilih'}
                </button>
              </div>
            </article>
          `;
        })
        .join('');

      const simDeal = deals.find((d) => d.id === state.simulatedDealId) || deals[0];
      const baseDeal = deals.find((d) => d.id === state.selectedDealId) || deals[0];

      dom.simDealTitle.textContent = `Simulasi Kesepakatan: ${simDeal.title}`;
      dom.applySimulatedDealBtn.textContent =
        state.selectedDealId === simDeal.id
          ? 'Sedang Digunakan di Ringkasan'
          : 'Gunakan Deal Ini ke Ringkasan';

      const equityDiff = simDeal.founderEquity - baseDeal.founderEquity;
      const commitmentDiff = simDeal.monthlyCommitment - baseDeal.monthlyCommitment;

      dom.dealComparisonContent.innerHTML = `
        <div class="grid grid-cols-1 gap-3 sm:grid-cols-3">
          <div class="rounded-xl border border-slate-100 bg-slate-50 p-3.5">
            <p class="text-[11px] font-semibold text-slate-500">Sisa Saham Pendiri</p>
            <p class="tabular-nums mt-1 text-lg font-extrabold text-slate-900">${simDeal.founderEquity}%</p>
            <p class="tabular-nums mt-0.5 text-[11px] font-medium ${
              equityDiff >= 0 ? 'text-medteal-700' : 'text-medamber-700'
            }">
              ${equityDiff === 0 ? 'Sama dengan deal aktif' : `${equityDiff > 0 ? '+' : ''}${equityDiff}% vs. deal aktif`}
            </p>
          </div>

          <div class="rounded-xl border border-slate-100 bg-slate-50 p-3.5">
            <p class="text-[11px] font-semibold text-slate-500">Cicilan / Komitmen Bulanan</p>
            <p class="tabular-nums mt-1 text-lg font-extrabold text-slate-900">${formatIDR(simDeal.monthlyCommitment)}<span class="text-xs font-medium text-slate-400">/bln</span></p>
            <p class="tabular-nums mt-0.5 text-[11px] font-medium ${
              commitmentDiff <= 0 ? 'text-medteal-700' : 'text-medamber-700'
            }">
              ${commitmentDiff === 0 ? 'Tidak ada selisih cicilan' : `${commitmentDiff > 0 ? '+' : ''}${formatIDR(commitmentDiff)}/bln vs. aktif`}
            </p>
          </div>

          <div class="rounded-xl border border-slate-100 bg-slate-50 p-3.5">
            <p class="text-[11px] font-semibold text-slate-500">Dukungan Dana &amp; Runway</p>
            <p class="tabular-nums mt-1 text-lg font-extrabold text-medteal-700">+${formatIDR(simDeal.addedCapital)}</p>
            <p class="tabular-nums mt-0.5 text-[11px] font-medium text-slate-600">
              Runway: ${simDeal.newRunway >= 24 ? '24+ bulan' : `${simDeal.newRunway.toFixed(1).replace('.', ',')} bulan`}
            </p>
          </div>
        </div>

        <div class="grid grid-cols-1 gap-4 md:grid-cols-2">
          <div class="rounded-xl border border-medteal-200/70 bg-medteal-50/40 p-4">
            <h4 class="text-xs font-bold uppercase tracking-wider text-medteal-800">Keunggulan Utama</h4>
            <ul class="mt-2 space-y-1.5 text-xs leading-relaxed text-slate-700">
              ${simDeal.pros.map((item) => `<li class="flex items-start gap-2"><span class="mt-1 h-1.5 w-1.5 shrink-0 rounded-full bg-medteal-600"></span><span>${item}</span></li>`).join('')}
            </ul>
          </div>

          <div class="rounded-xl border border-amber-200/70 bg-amber-50/40 p-4">
            <h4 class="text-xs font-bold uppercase tracking-wider text-medamber-800">Syarat &amp; Risiko</h4>
            <ul class="mt-2 space-y-1.5 text-xs leading-relaxed text-slate-700">
              ${simDeal.cons.map((item) => `<li class="flex items-start gap-2"><span class="mt-1 h-1.5 w-1.5 shrink-0 rounded-full bg-medamber-600"></span><span>${item}</span></li>`).join('')}
            </ul>
          </div>
        </div>

        <div class="rounded-xl border border-slate-200 bg-slate-50/80 p-3.5 text-xs text-slate-600">
          <span class="font-bold text-slate-800">Ketentuan Pemberi Dana:</span> ${simDeal.terms}
        </div>
      `;

      document.querySelectorAll('.sim-deal-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.simulatedDealId = btn.dataset.simDeal;
          updateUI();
        });
      });

      document.querySelectorAll('.pick-deal-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const id = btn.dataset.pickDeal;
          state.selectedDealId = id;
          state.simulatedDealId = id;
          showToast('Kesepakatan pendanaan aktif diperbarui.');
          updateUI();
        });
      });
    }

    function renderStressTest(stressData) {
      const setToggleVisual = (btnId, badgeId, active) => {
        const btn = document.getElementById(btnId);
        const badge = document.getElementById(badgeId);
        if (!btn || !badge) return;

        if (active) {
          btn.classList.add('border-amber-500', 'bg-amber-50/70', 'ring-2', 'ring-amber-500/20');
          badge.textContent = 'Aktif';
          badge.className = 'rounded-full bg-medamber-600 px-2.5 py-0.5 text-[11px] font-bold text-white';
        } else {
          btn.classList.remove('border-amber-500', 'bg-amber-50/70', 'ring-2', 'ring-amber-500/20');
          badge.textContent = 'Nonaktif';
          badge.className = 'rounded-full bg-slate-200 px-2.5 py-0.5 text-[11px] font-bold text-slate-600';
        }
      };

      setToggleVisual('stressBtnPermit', 'badgePermit', state.stress.permitDelay);
      setToggleVisual('stressBtnCogs', 'badgeCogs', state.stress.cogsSpike);
      setToggleVisual('stressBtnReceivables', 'badgeReceivables', state.stress.slowReceivables);

      const activeNames = [];
      if (state.stress.permitDelay) activeNames.push('Keterlambatan Izin Operasional 2 Bulan');
      if (state.stress.cogsSpike) activeNames.push('Kenaikan Harga Bahan Baku Obat 20%');
      if (state.stress.slowReceivables) activeNames.push('Piutang Klinik Belum Cair');

      const isDeficit = stressData.stressDeficitMonth !== null;

      dom.stressResultBox.innerHTML = `
        <div class="flex flex-col justify-between gap-3 sm:flex-row sm:items-center">
          <div>
            <p class="text-xs font-bold uppercase tracking-wider ${
              isDeficit ? 'text-rose-600' : 'text-medteal-700'
            }">
              ${
                !stressData.anyStressActive
                  ? 'Mode Normal (Belum Ada Skenario Darurat Aktif)'
                  : isDeficit
                  ? `Defisit Kas Terdeteksi pada Bulan ke-${stressData.stressDeficitMonth}`
                  : 'Bertahan: Saldo Kas Tetap Positif Selama 12 Bulan'
              }
            </p>
            <p class="mt-1 text-xs text-slate-600 sm:text-sm">
              ${
                activeNames.length > 0
                  ? `Skenario aktif: <span class="font-bold text-slate-800">${activeNames.join(' + ')}</span>.`
                  : 'Aktifkan skenario di atas untuk menguji ketahanan Cash Runway Anda.'
              }
            </p>
          </div>
          <div class="shrink-0 rounded-xl border border-slate-200 bg-white px-3.5 py-2.5 text-right">
            <span class="block text-[11px] font-semibold text-slate-400">Runway Stress Test</span>
            <span class="tabular-nums text-base font-extrabold ${
              isDeficit ? 'text-rose-600' : 'text-medteal-700'
            }">
              ${stressData.stressRunwayEst.toFixed(1).replace('.', ',')} bln
            </span>
            <span class="tabular-nums block text-[11px] font-medium text-slate-500">
              Perubahan: ${stressData.runwayDelta > 0 ? '+' : ''}${stressData.runwayDelta.toFixed(1).replace('.', ',')} bln
            </span>
          </div>
        </div>

        <div class="mt-3.5 rounded-xl border border-slate-200/80 bg-white p-3 text-xs leading-relaxed text-slate-600">
          <span class="font-bold text-slate-800">Catatan Mitigasi:</span>
          ${
            isDeficit
              ? 'Pertimbangkan pengajuan izin lebih awal, negosiasi termin pembayaran dengan pemasok obat/alkes, serta penyediaan cadangan kas darurat sebelum ekspansi penuh.'
              : 'Arus kas mampu menahan guncangan pada parameter saat ini; tetap jaga perputaran stok dan penagihan piutang fasilitas kesehatan.'
          }
        </div>
      `;

      const svg = dom.stressChartSvg;
      const width = 640;
      const height = 230;
      const padLeft = 64;
      const padRight = 20;
      const padTop = 18;
      const padBottom = 32;
      const plotW = width - padLeft - padRight;
      const plotH = height - padTop - padBottom;

      const allVals = [...stressData.normalSeries, ...stressData.stressSeries, 0];
      const maxVal = Math.max(...allVals);
      const minVal = Math.min(...allVals);
      const span = Math.max(1, maxVal - minVal);

      const xPos = (idx) => padLeft + (idx / 12) * plotW;
      const yPos = (val) => padTop + ((maxVal - val) / span) * plotH;

      const normalPath = stressData.normalSeries
        .map((v, i) => `${i === 0 ? 'M' : 'L'} ${xPos(i).toFixed(1)} ${yPos(v).toFixed(1)}`)
        .join(' ');

      const stressPath = stressData.stressSeries
        .map((v, i) => `${i === 0 ? 'M' : 'L'} ${xPos(i).toFixed(1)} ${yPos(v).toFixed(1)}`)
        .join(' ');

      const zeroY = yPos(0);
      const showZeroLine = minVal < 0 && maxVal > 0;

      const xLabels = [0, 2, 4, 6, 8, 10, 12]
        .map(
          (m) => `
          <text x="${xPos(m).toFixed(1)}" y="${height - 8}" text-anchor="middle" fill="#64748b" font-size="11" font-family="Inter, sans-serif">
            Bln ${m}
          </text>
        `
        )
        .join('');

      const formatShortJuta = (val) => {
        const juta = val / 1000000;
        if (Math.abs(juta) >= 1000) {
          return `${(juta / 1000).toFixed(1).replace('.', ',')}M`;
        }
        return `${Math.round(juta)}jt`;
      };

      svg.innerHTML = `
        <line x1="${padLeft}" y1="${padTop}" x2="${padLeft}" y2="${padTop + plotH}" stroke="#e2e8f0" stroke-width="1" />
        <line x1="${padLeft}" y1="${padTop + plotH}" x2="${width - padRight}" y2="${padTop + plotH}" stroke="#cbd5e1" stroke-width="1.2" />
        ${
          showZeroLine
            ? `<line x1="${padLeft}" y1="${zeroY.toFixed(1)}" x2="${width - padRight}" y2="${zeroY.toFixed(1)}" stroke="#e11d48" stroke-width="1.2" stroke-dasharray="4 4" />
               <text x="${padLeft - 6}" y="${(zeroY + 3).toFixed(1)}" text-anchor="end" fill="#e11d48" font-size="10" font-weight="700" font-family="Inter, sans-serif">Rp 0</text>`
            : ''
        }
        <text x="${padLeft - 6}" y="${(padTop + 8).toFixed(1)}" text-anchor="end" fill="#64748b" font-size="10" font-family="Inter, sans-serif">${formatShortJuta(maxVal)}</text>
        <text x="${padLeft - 6}" y="${(padTop + plotH).toFixed(1)}" text-anchor="end" fill="#64748b" font-size="10" font-family="Inter, sans-serif">${formatShortJuta(minVal)}</text>

        <path d="${normalPath}" fill="none" stroke="#0d9488" stroke-width="2.8" stroke-linecap="round" stroke-linejoin="round" />
        <path d="${stressPath}" fill="none" stroke="#d97706" stroke-width="2.8" stroke-dasharray="${stressData.anyStressActive ? '0' : '5 4'}" stroke-linecap="round" stroke-linejoin="round" />

        ${xLabels}
      `;
    }

    function renderOnePager(metrics, deals, stressData) {
      const preset = PRESETS[state.presetKey] || PRESETS.apotek;
      const selectedDeal = deals.find((d) => d.id === state.selectedDealId) || deals[0];

      if (!state.pitchCustomized) {
        state.pitch = preset.pitch;
      }
      if (dom.elevatorPitchInput.value !== state.pitch) {
        dom.elevatorPitchInput.value = state.pitch;
      }

      const effectiveModal = state.modal + (selectedDeal ? selectedDeal.addedCapital : 0);
      const effectiveBurn = metrics.netBurn + (selectedDeal ? selectedDeal.monthlyCommitment : 0);
      const runwayVal =
        effectiveBurn <= 0 ? 36 : Math.max(0, effectiveModal / effectiveBurn);

      dom.opBusinessName.textContent = state.businessName || preset.businessName;
      dom.opCategoryLabel.textContent = `Profil Usaha: ${preset.label} • Kerangka Pendanaan Bab 10`;
      dom.opRunwayBadge.textContent =
        runwayVal >= 24 ? '24+ Bulan' : `${runwayVal.toFixed(1).replace('.', ',')} Bulan`;

      dom.opModal.textContent = formatIDR(effectiveModal);
      dom.opOpex.textContent = formatIDR(state.opex);
      dom.opRevenue.textContent = formatIDR(state.revenue);
      dom.opFounderEquity.textContent = `${selectedDeal.founderEquity}%`;
      dom.opPitchPreview.textContent = state.pitch;

      dom.opSelectedDealName.textContent = selectedDeal.title;
      dom.opSelectedDealDetail.textContent = `Dukungan dana +${formatIDR(selectedDeal.addedCapital)}, komitmen/cicilan ${formatIDR(selectedDeal.monthlyCommitment)}/bln, sisa saham pendiri ${selectedDeal.founderEquity}%.`;

      if (!stressData.anyStressActive) {
        dom.opStressSummaryTitle.textContent = 'Belum Ada Skenario Darurat Aktif';
        dom.opStressSummaryDetail.textContent = `Estimasi runway 12 bulan normal: ${stressData.normalRunwayEst.toFixed(1).replace('.', ',')} bulan.`;
      } else if (stressData.stressDeficitMonth !== null) {
        dom.opStressSummaryTitle.textContent = `Defisit Kas pada Bulan ke-${stressData.stressDeficitMonth}`;
        dom.opStressSummaryDetail.textContent = `Runway tertekan menjadi ${stressData.stressRunwayEst.toFixed(1).replace('.', ',')} bulan akibat skenario darurat aktif.`;
      } else {
        dom.opStressSummaryTitle.textContent = 'Bertahan Sepanjang 12 Bulan';
        dom.opStressSummaryDetail.textContent = `Runway stress test: ${stressData.stressRunwayEst.toFixed(1).replace('.', ',')} bulan dengan saldo kas akhir positif.`;
      }

      const now = new Date();
      dom.opGeneratedDate.textContent = `Diperbarui: ${now.toLocaleDateString('id-ID', {
        day: 'numeric',
        month: 'long',
        year: 'numeric'
      })}`;
    }

    function syncFormControls() {
      dom.businessNameInput.value = state.businessName;
      dom.modalSlider.value = state.modal;
      dom.modalNumber.value = formatNumberID(state.modal);
      dom.opexSlider.value = state.opex;
      dom.opexNumber.value = formatNumberID(state.opex);
      dom.revenueSlider.value = state.revenue;
      dom.revenueNumber.value = formatNumberID(state.revenue);
      dom.equitySlider.value = state.equity;
      dom.marginSlider.value = state.margin;
      dom.rampSlider.value = state.ramp;

      dom.equityBadge.textContent = `${state.equity}%`;
      dom.founderKeepBadge.textContent = `${100 - state.equity}%`;
      dom.marginValue.textContent = `${state.margin}%`;
      dom.rampValue.textContent = `${state.ramp}%`;

      document.querySelectorAll('.preset-btn').forEach((btn) => {
        const isCurrent = btn.dataset.preset === state.presetKey;
        btn.classList.toggle('border-medteal-600', isCurrent);
        btn.classList.toggle('bg-medteal-50', isCurrent);
        btn.classList.toggle('text-medteal-700', isCurrent);
      });
    }

    function updateUI() {
      syncFormControls();
      const metrics = calculateBaselineMetrics();
      const deals = generateDealOffers(metrics);
      const selectedDeal = deals.find((d) => d.id === state.selectedDealId) || deals[0];
      const stressData = calculateStressProjection(selectedDeal);

      renderSummaryPanel(metrics, deals, stressData);
      renderDealRoom(deals);
      renderStressTest(stressData);
      renderOnePager(metrics, deals, stressData);
    }

    function switchTab(targetTabId) {
      state.activeTab = targetTabId;

      document.querySelectorAll('.tab-panel').forEach((panel) => {
        panel.classList.toggle('hidden', panel.id !== targetTabId);
      });

      document.querySelectorAll('.tab-btn').forEach((btn) => {
        const active = btn.dataset.tab === targetTabId;
        const badge = btn.querySelector('span:first-child');

        btn.classList.toggle('border-medteal-600', active);
        btn.classList.toggle('bg-medteal-50/70', active);
        btn.classList.toggle('text-medteal-700', active);
        btn.classList.toggle('font-bold', active);

        btn.classList.toggle('border-transparent', !active);
        btn.classList.toggle('text-slate-600', !active);
        btn.classList.toggle('font-semibold', !active);

        if (badge) {
          badge.classList.toggle('bg-medteal-600', active);
          badge.classList.toggle('text-white', active);
          badge.classList.toggle('bg-slate-200', !active);
          badge.classList.toggle('text-slate-700', !active);
        }
      });

      const nextMap = {
        'tab-lab': { label: 'Lanjut ke Ruang Negosiasi (Deal Room) →', target: 'tab-dealroom' },
        'tab-dealroom': { label: 'Lanjut ke Stress Test Arus Kas →', target: 'tab-stress' },
        'tab-stress': { label: 'Lanjut ke Generator One-Pager Pitch →', target: 'tab-pitch' },
        'tab-pitch': { label: 'Kembali ke Lab Biaya & Runway', target: 'tab-lab' }
      };

      const nextInfo = nextMap[targetTabId] || nextMap['tab-lab'];
      dom.quickNextTabBtn.textContent = nextInfo.label;
      dom.quickNextTabBtn.dataset.targetTab = nextInfo.target;
    }

    function fallbackCopy(text, successMsg) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        showToast(successMsg);
      } catch (e) {
        showToast('Gagal menyalin otomatis, silakan salin secara manual.');
      } finally {
        document.body.removeChild(ta);
      }
    }

    function copyTextToClipboard(text, successMsg) {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard
          .writeText(text)
          .then(() => showToast(successMsg))
          .catch(() => fallbackCopy(text, successMsg));
      } else {
        fallbackCopy(text, successMsg);
      }
    }

    function buildShareUrl() {
      const baseUrl =
        window.location && window.location.href && window.location.href.startsWith('http')
          ? window.location.href.split('#')[0].split('?')[0]
          : 'https://medfund-studio.example.app/';

      const params = new URLSearchParams({
        preset: state.presetKey,
        name: state.businessName || '',
        modal: String(state.modal),
        opex: String(state.opex),
        revenue: String(state.revenue),
        equity: String(state.equity),
        deal: state.selectedDealId
      });

      return `${baseUrl}?${params.toString()}`;
    }

    function applySharedUrlParams() {
      try {
        const searchParams = new URLSearchParams(window.location.search || '');
        if (!searchParams.toString()) return;

        const presetKey = searchParams.get('preset');
        if (presetKey && PRESETS[presetKey]) {
          state.presetKey = presetKey;
          state.pitch = PRESETS[presetKey].pitch;
        }

        const sharedName = searchParams.get('name');
        if (sharedName) {
          state.businessName = sharedName.slice(0, 80);
        }

        const numFields = [
          { key: 'modal', min: 50000000, max: 10000000000 },
          { key: 'opex', min: 10000000, max: 3000000000 },
          { key: 'revenue', min: 0, max: 5000000000 },
          { key: 'equity', min: 0, max: 49 }
        ];

        numFields.forEach(({ key, min, max }) => {
          const raw = searchParams.get(key);
          if (raw !== null && raw !== '') {
            const parsed = Number(raw);
            if (!Number.isNaN(parsed)) {
              state[key] = Math.min(max, Math.max(min, Math.round(parsed)));
            }
          }
        });

        const dealParam = searchParams.get('deal');
        if (['bootstrap', 'kur', 'angel', 'crowdfunding'].includes(dealParam)) {
          state.selectedDealId = dealParam;
          state.simulatedDealId = dealParam;
        }
      } catch (err) {
        console.warn('Tidak dapat membaca parameter URL:', err);
      }
    }

    function getFullHtmlSource() {
      const htmlEl = document.documentElement;
      return `<!DOCTYPE html>\n${htmlEl ? htmlEl.outerHTML : ''}`;
    }

    function shareSimulation() {
      const metrics = calculateBaselineMetrics();
      const deals = generateDealOffers(metrics);
      const selectedDeal = deals.find((d) => d.id === state.selectedDealId) || deals[0];
      const shareUrl = buildShareUrl();

      const shareText = `${state.businessName || 'Usaha Kesehatan'} — Modal ${formatIDR(
        state.modal
      )}, OpEx ${formatIDR(state.opex)}/bln, Deal terpilih: ${selectedDeal.title}.`;

      if (navigator.share) {
        navigator
          .share({
            title: 'MedFund Studio: Simulasi Pendanaan Kesehatan & Farmasi',
            text: shareText,
            url: shareUrl
          })
          .then(() => showToast('Simulasi berhasil dibagikan.'))
          .catch((err) => {
            if (err && err.name !== 'AbortError') {
              copyTextToClipboard(`${shareText} ${shareUrl}`, 'Tautan & ringkasan simulasi disalin ke clipboard.');
            }
          });
      } else {
        copyTextToClipboard(`${shareText} ${shareUrl}`, 'Tautan & ringkasan simulasi disalin ke clipboard.');
      }
    }

    function shareToWhatsApp() {
      const metrics = calculateBaselineMetrics();
      const deals = generateDealOffers(metrics);
      const selectedDeal = deals.find((d) => d.id === state.selectedDealId) || deals[0];
      const shareUrl = buildShareUrl();

      const waMessage = [
        '*MedFund Studio — Ringkasan Pendanaan*',
        `Usaha: *${state.businessName || 'Usaha Kesehatan'}*`,
        `Modal Awal: ${formatIDR(state.modal)}`,
        `OpEx / Bln: ${formatIDR(state.opex)}`,
        `Target Omzet / Bln: ${formatIDR(state.revenue)}`,
        `Deal Terpilih: *${selectedDeal.title}* (Sisa Saham Pendiri ${selectedDeal.founderEquity}%)`,
        `Tautan Simulasi: ${shareUrl}`
      ].join('\n');

      window.open(`https://wa.me/?text=${encodeURIComponent(waMessage)}`, '_blank', 'noopener,noreferrer');
      showToast('Membuka WhatsApp untuk berbagi simulasi...');
    }

    function copySummaryText() {
      const metrics = calculateBaselineMetrics();
      const deals = generateDealOffers(metrics);
      const selectedDeal = deals.find((d) => d.id === state.selectedDealId) || deals[0];

      const summary = [
        `RINGKASAN ONE-PAGER — ${state.businessName}`,
        `Modal Awal: ${formatIDR(state.modal)} | OpEx/Bln: ${formatIDR(state.opex)} | Target Omzet/Bln: ${formatIDR(state.revenue)}`,
        `Strategi Pendanaan: ${selectedDeal.title} (+${formatIDR(selectedDeal.addedCapital)}, Sisa Saham Pendiri ${selectedDeal.founderEquity}%)`,
        `Tautan Share: ${buildShareUrl()}`,
        `Elevator Pitch: ${state.pitch}`
      ].join('\n');

      copyTextToClipboard(summary, 'Ringkasan proposal berhasil disalin ke clipboard.');
    }

    document.addEventListener('DOMContentLoaded', () => {
      const ids = [
        'toastMessage',
        'toastText',
        'shareAppBtn',
        'copyHtmlSourceBtn',
        'copyShareLinkBtn',
        'shareWhatsAppBtn',
        'panelShareBtn',
        'panelCopyHtmlBtn',
        'businessNameInput',
        'modalSlider',
        'modalNumber',
        'opexSlider',
        'opexNumber',
        'revenueSlider',
        'revenueNumber',
        'equitySlider',
        'equityBadge',
        'founderKeepBadge',
        'marginSlider',
        'marginValue',
        'rampSlider',
        'rampValue',
        'dealCardsGrid',
        'simDealTitle',
        'dealComparisonContent',
        'applySimulatedDealBtn',
        'stressBtnPermit',
        'badgePermit',
        'stressBtnCogs',
        'badgeCogs',
        'stressBtnReceivables',
        'badgeReceivables',
        'resetStressBtn',
        'stressResultBox',
        'stressChartSvg',
        'elevatorPitchInput',
        'autoGeneratePitchBtn',
        'copySummaryBtn',
        'printPdfBtn',
        'opBusinessName',
        'opCategoryLabel',
        'opRunwayBadge',
        'opModal',
        'opOpex',
        'opRevenue',
        'opFounderEquity',
        'opPitchPreview',
        'opSelectedDealName',
        'opSelectedDealDetail',
        'opStressSummaryTitle',
        'opStressSummaryDetail',
        'opGeneratedDate',
        'summaryProfileTitle',
        'cashHealthBadge',
        'summaryRunway',
        'summaryRunwayNote',
        'summaryFounderEquity',
        'summaryInvestorEquity',
        'summaryModal',
        'summaryOpex',
        'summaryGrossProfit',
        'summaryNetBurn',
        'summaryBreakEven',
        'summarySelectedDealName',
        'summaryInstallment',
        'bufferRatioLabel',
        'runwayGaugeSvg',
        'quickNextTabBtn'
      ];

      ids.forEach((id) => {
        dom[id] = document.getElementById(id);
      });

      applySharedUrlParams();

      const handleCopyHtml = () => {
        copyTextToClipboard(getFullHtmlSource(), 'Kode HTML lengkap (index.html) berhasil disalin.');
      };

      dom.shareAppBtn.addEventListener('click', shareSimulation);
      dom.panelShareBtn.addEventListener('click', shareSimulation);
      dom.copyHtmlSourceBtn.addEventListener('click', handleCopyHtml);
      dom.panelCopyHtmlBtn.addEventListener('click', handleCopyHtml);
      dom.copyShareLinkBtn.addEventListener('click', () => {
        copyTextToClipboard(buildShareUrl(), 'Tautan share simulasi berhasil disalin.');
      });
      dom.shareWhatsAppBtn.addEventListener('click', shareToWhatsApp);

      document.querySelectorAll('.tab-btn').forEach((btn) => {
        btn.addEventListener('click', () => switchTab(btn.dataset.tab));
      });

      dom.quickNextTabBtn.addEventListener('click', () => {
        switchTab(dom.quickNextTabBtn.dataset.targetTab || 'tab-dealroom');
      });

      document.querySelectorAll('.preset-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const preset = PRESETS[btn.dataset.preset];
          if (!preset) return;
          state.presetKey = preset.key;
          state.businessName = preset.businessName;
          state.modal = preset.modal;
          state.opex = preset.opex;
          state.revenue = preset.revenue;
          state.equity = preset.equity;
          state.margin = preset.margin;
          state.ramp = preset.ramp;
          state.pitch = preset.pitch;
          state.pitchCustomized = false;
          showToast(`Profil "${preset.label}" dimuat.`);
          updateUI();
        });
      });

      dom.businessNameInput.addEventListener('input', (e) => {
        state.businessName = e.target.value;
        updateUI();
      });

      const bindSliderAndNumber = (sliderEl, numberEl, stateKey, minVal, maxVal) => {
        sliderEl.addEventListener('input', (e) => {
          state[stateKey] = Number(e.target.value);
          updateUI();
        });
        numberEl.addEventListener('change', (e) => {
          const parsed = parseNumericInput(e.target.value);
          state[stateKey] = Math.min(maxVal, Math.max(minVal, parsed));
          updateUI();
        });
      };

      bindSliderAndNumber(dom.modalSlider, dom.modalNumber, 'modal', 50000000, 10000000000);
      bindSliderAndNumber(dom.opexSlider, dom.opexNumber, 'opex', 10000000, 3000000000);
      bindSliderAndNumber(dom.revenueSlider, dom.revenueNumber, 'revenue', 0, 5000000000);

      dom.equitySlider.addEventListener('input', (e) => {
        state.equity = Number(e.target.value);
        updateUI();
      });

      dom.marginSlider.addEventListener('input', (e) => {
        state.margin = Number(e.target.value);
        updateUI();
      });

      dom.rampSlider.addEventListener('input', (e) => {
        state.ramp = Number(e.target.value);
        updateUI();
      });

      dom.applySimulatedDealBtn.addEventListener('click', () => {
        state.selectedDealId = state.simulatedDealId;
        showToast('Kesepakatan simulasi ditetapkan sebagai deal aktif.');
        updateUI();
      });

      dom.stressBtnPermit.addEventListener('click', () => {
        state.stress.permitDelay = !state.stress.permitDelay;
        updateUI();
      });

      dom.stressBtnCogs.addEventListener('click', () => {
        state.stress.cogsSpike = !state.stress.cogsSpike;
        updateUI();
      });

      dom.stressBtnReceivables.addEventListener('click', () => {
        state.stress.slowReceivables = !state.stress.slowReceivables;
        updateUI();
      });

      dom.resetStressBtn.addEventListener('click', () => {
        state.stress.permitDelay = false;
        state.stress.cogsSpike = false;
        state.stress.slowReceivables = false;
        showToast('Skenario dikembalikan ke kondisi normal.');
        updateUI();
      });

      dom.elevatorPitchInput.addEventListener('input', (e) => {
        state.pitch = e.target.value;
        state.pitchCustomized = true;
        dom.opPitchPreview.textContent = state.pitch;
      });

      dom.autoGeneratePitchBtn.addEventListener('click', () => {
        const metrics = calculateBaselineMetrics();
        const deals = generateDealOffers(metrics);
        const selectedDeal = deals.find((d) => d.id === state.selectedDealId) || deals[0];
        const preset = PRESETS[state.presetKey] || PRESETS.apotek;

        state.pitch = `${state.businessName || preset.label} menargetkan omzet bulanan ${formatIDR(
          state.revenue
        )} dengan biaya operasional ${formatIDR(state.opex)}/bulan. Melalui skema ${
          selectedDeal.title
        } (+${formatIDR(selectedDeal.addedCapital)} dukungan dana), kami memperkuat ketahanan arus kas dan memperluas layanan kesehatan berkualitas.`;
        state.pitchCustomized = true;
        showToast('Elevator pitch diperbarui otomatis.');
        updateUI();
      });

      dom.copySummaryBtn.addEventListener('click', copySummaryText);

      dom.printPdfBtn.addEventListener('click', () => {
        switchTab('tab-pitch');
        setTimeout(() => {
          window.print();
        }, 120);
      });

      switchTab(state.activeTab);
      updateUI();
    });
  </script>

</body></html>
