<script>
  import ScrollReveal from './ScrollReveal.svelte';
</script>

<section id="proyectos" class="projects">
  <div class="container">
    <ScrollReveal>
      <div class="section-header">
        <h2>Proyectos <span class="highlight">Destacados</span></h2>
        <p>Descubre nuestra selección de propiedades premium en las mejores ubicaciones.</p>
      </div>
    </ScrollReveal>
    
    <div class="projects-grid">
      <ScrollReveal delay={100}>
        <div class="project-card">
        <div class="project-image">
          <div class="project-badge sale">Venta</div>
          <svg viewBox="0 0 400 280" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect fill="#e9ecef" width="400" height="280"/>
            <rect x="50" y="120" width="300" height="120" fill="#1a3a52"/>
            <path d="M50 120 L200 60 L350 120" fill="#2d5973"/>
            <rect x="100" y="180" width="50" height="60" fill="#c9a55c"/>
            <rect x="200" y="150" width="60" height="30" fill="#6c757d"/>
            <rect x="280" y="150" width="60" height="30" fill="#6c757d"/>
            <rect x="80" y="80" width="240" height="15" fill="#495057" opacity="0.3"/>
            <circle cx="320" cy="100" r="25" fill="#c9a55c" opacity="0.5"/>
          </svg>
        </div>
        <div class="project-content">
          <h3>Villa Moderna Residencial</h3>
          <p class="project-location">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
              <circle cx="12" cy="10" r="3"/>
            </svg>
            Cajamarca, Perú
          </p>
          <div class="project-price">$350,000</div>
          <div class="project-features">
            <span>
              <svg viewBox="0 0 24 24" fill="currentColor">
                <path d="M7 13c1.66 0 3-1.34 3-3S8.66 7 7 7s-3 1.34-3 3 1.34 3 3 3zm12-6h-6v7H3V6H1v15h2v-3h18v3h2v-9c0-2.21-1.79-4-4-4z"/>
              </svg>
              4
            </span>
            <span>
              <svg viewBox="0 0 24 24" fill="currentColor">
                <path d="M21 10H7V7c0-1.1.9-2 2-2s2 .9 2 2h2c0-2.21-1.79-4-4-4S5 4.79 5 7v3H3v11h18V10zm-2 9H5v-7h14v7z"/>
              </svg>
              3
            </span>
            <span>
              <svg viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
              </svg>
              320 m²
            </span>
          </div>
        </div>
      </ScrollReveal>
      
      <ScrollReveal delay={200}>
        <div class="project-card">
          <div class="project-image">
            <div class="project-badge sale">Venta</div>
          <svg viewBox="0 0 400 280" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect fill="#e9ecef" width="400" height="280"/>
            <rect x="80" y="50" width="240" height="200" fill="#2d5973"/>
            <g opacity="0.8">
              <rect x="100" y="80" width="50" height="50" fill="#1a3a52"/>
              <rect x="170" y="80" width="50" height="50" fill="#1a3a52"/>
              <rect x="240" y="80" width="50" height="50" fill="#1a3a52"/>
              <rect x="100" y="150" width="50" height="50" fill="#1a3a52"/>
              <rect x="170" y="150" width="50" height="50" fill="#1a3a52"/>
              <rect x="240" y="150" width="50" height="50" fill="#1a3a52"/>
            </g>
            <rect x="130" y="190" width="40" height="60" fill="#c9a55c"/>
          </svg>
        </div>
        <div class="project-content">
          <h3>Departamento de Lujo</h3>
          <p class="project-location">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
              <circle cx="12" cy="10" r="3"/>
            </svg>
            Cajamarca, Perú
          </p>
          <div class="project-price">$180,000</div>
          <div class="project-features">
            <span>
              <svg viewBox="0 0 24 24" fill="currentColor">
                <path d="M7 13c1.66 0 3-1.34 3-3S8.66 7 7 7s-3 1.34-3 3 1.34 3 3 3zm12-6h-6v7H3V6H1v15h2v-3h18v3h2v-9c0-2.21-1.79-4-4-4z"/>
              </svg>
              3
            </span>
            <span>
              <svg viewBox="0 0 24 24" fill="currentColor">
                <path d="M21 10H7V7c0-1.1.9-2 2-2s2 .9 2 2h2c0-2.21-1.79-4-4-4S5 4.79 5 7v3H3v11h18V10zm-2 9H5v-7h14v7z"/>
              </svg>
              2
            </span>
            <span>
              <svg viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
              </svg>
              150 m²
            </span>
          </div>
        </div>
      </ScrollReveal>
      
      <ScrollReveal delay={300}>
        <div class="project-card">
          <div class="project-image">
            <div class="project-badge available">Disponible</div>
          <svg viewBox="0 0 400 280" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect fill="#e9ecef" width="400" height="280"/>
            <rect x="50" y="100" width="300" height="120" fill="#6c757d" opacity="0.3"/>
            <path d="M50 150 Q 100 120, 150 150 T 250 150 T 350 150" stroke="#1a3a52" stroke-width="3" fill="none"/>
            <circle cx="80" cy="180" r="15" fill="#2d5973"/>
            <circle cx="180" cy="160" r="20" fill="#c9a55c" opacity="0.6"/>
            <circle cx="280" cy="190" r="12" fill="#2d5973"/>
            <rect x="100" y="220" width="200" height="5" fill="#495057"/>
            <text x="200" y="140" text-anchor="middle" fill="#1a3a52" font-size="18" font-weight="600">Terreno Premium</text>
          </svg>
        </div>
        <div class="project-content">
          <h3>Terreno Premium Urbanizable</h3>
          <p class="project-location">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
              <circle cx="12" cy="10" r="3"/>
            </svg>
            Cajamarca, Perú
          </p>
          <div class="project-price">$95,000</div>
          <div class="project-features">
            <span>
              <svg viewBox="0 0 24 24" fill="currentColor">
                <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
              </svg>
              500 m²
            </span>
          </div>
        </div>
      </ScrollReveal>
    </div>
  </div>
</section>

<style>
  .projects {
    padding: 5rem 0;
    background: linear-gradient(to bottom, #ffffff 0%, #f8f9fa 100%);
  }
  
  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }
  
  @media (max-width: 768px) {
    .projects {
      padding: 3.5rem 0;
    }
    
    .container {
      padding: 0 1.2rem;
    }
    
    .section-header {
      margin-bottom: 2.5rem;
    }
    
    .section-header h2 {
      font-size: 1.8rem;
      margin-bottom: 0.8rem;
    }
    
    .section-header p {
      font-size: 0.95rem;
      padding: 0 0.5rem;
    }
    
    .projects-grid {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }
    
    .project-card {
      margin: 0;
    }
    
    .project-image {
      height: 220px;
    }
    
    .project-badge {
      top: 12px;
      right: 12px;
      padding: 0.4rem 0.9rem;
      font-size: 0.75rem;
    }
    
    .project-content {
      padding: 1.5rem 1.2rem;
    }
    
    .project-content h3 {
      font-size: 1.2rem;
      margin-bottom: 0.6rem;
    }
    
    .project-location {
      font-size: 0.85rem;
      margin-bottom: 0.8rem;
    }
    
    .project-price {
      font-size: 1.6rem;
      margin: 0.8rem 0;
    }
    
    .project-features {
      gap: 0.8rem;
      flex-wrap: wrap;
    }
    
    .project-features span {
      font-size: 0.85rem;
    }
  }
  
  .section-header {
    text-align: center;
    margin-bottom: 4rem;
  }
  
  .section-header h2 {
    font-size: clamp(2rem, 5vw, 3rem);
    color: #1a3a52;
    margin-bottom: 1rem;
    font-weight: 700;
  }
  
  .highlight {
    color: #c9a55c;
  }
  
  .section-header p {
    color: #6c757d;
    font-size: 1.1rem;
    max-width: 600px;
    margin: 0 auto;
  }
  
  .projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 2.5rem;
  }
  
  .project-card {
    background: white;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 5px 20px rgba(0,0,0,0.08);
    transition: all 0.3s ease;
  }
  
  .project-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 15px 40px rgba(0,0,0,0.15);
  }
  
  .project-image {
    position: relative;
    height: 280px;
    overflow: hidden;
    background: #e9ecef;
  }
  
  .project-image svg {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.5s ease;
  }
  
  .project-card:hover .project-image svg {
    transform: scale(1.1);
  }
  
  .project-badge {
    position: absolute;
    top: 20px;
    left: 20px;
    padding: 0.5rem 1.2rem;
    border-radius: 25px;
    font-size: 0.85rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 1px;
  }
  
  .project-badge.sale {
    background: #c9a55c;
    color: white;
  }
  
  .project-badge.available {
    background: #28a745;
    color: white;
  }
  
  .project-content {
    padding: 2rem;
  }
  
  .project-content h3 {
    font-size: 1.4rem;
    color: #1a3a52;
    margin-bottom: 0.8rem;
    font-weight: 600;
  }
  
  .project-location {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    color: #6c757d;
    font-size: 0.95rem;
    margin-bottom: 1rem;
  }
  
  .project-location svg {
    width: 18px;
    height: 18px;
  }
  
  .project-price {
    font-size: 1.8rem;
    color: #c9a55c;
    font-weight: 700;
    margin-bottom: 1.2rem;
  }
  
  .project-features {
    display: flex;
    gap: 1.5rem;
    padding-top: 1rem;
    border-top: 1px solid #e9ecef;
  }
  
  .project-features span {
    display: flex;
    align-items: center;
    gap: 0.4rem;
    color: #495057;
    font-size: 0.95rem;
    font-weight: 500;
  }
  
  .project-features svg {
    width: 18px;
    height: 18px;
    color: #c9a55c;
  }
</style>
