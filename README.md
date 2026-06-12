import React from 'react';

export default function App() {
  return (
    <div style={styles.body}>
      {/* Hero */}
      <section style={styles.hero}>
        <h1 style={styles.h1}>Halo, Saya [Ruhyana] 👋</h1>
        <p style={styles.subtitle}>Web Developer | React + Laravel</p>
        <p style={styles.desc}>
          Bikin website cepat, rapi, responsif. 
          Spesialis landing page & sistem web buat UMKM.
        </p>
        <a href="#kontak" style={styles.btn}>Hubungi Saya</a>
      </section>

      {/* Skill */}
      <section style={styles.section}>
        <h2 style={styles.h2}>Skill Saya</h2>
        <div style={styles.skillGrid}>
          <div style={styles.card}>HTML, CSS, Tailwind</div>
          <div style={styles.card}>React.js</div>
          <div style={styles.card}>Laravel + MySQL</div>
          <div style={styles.card}>API Integration</div>
        </div>
      </section>

      {/* Portfolio */}
      <section style={styles.section}>
        <h2 style={styles.h2}>Portofolio</h2>
        <div style={styles.portoGrid}>
          <div style={styles.card}>
            <h3>Landing Page Bengkel</h3>
            <p>React + Tailwind. Load cepat, SEO friendly</p>
            <a href="[link demo 1]" style={styles.link}>Lihat Demo →</a>
          </div>
          <div style={styles.card}>
            <h3>Sistem Kasir Laravel</h3>
            <p>CRUD lengkap, login multi user, export Excel</p>
            <a href="[link demo 2]" style={styles.link}>Lihat Demo →</a>
          </div>
        </div>
      </section>

      {/* Kontak */}
      <section id="kontak" style={styles.section}>
        <h2 style={styles.h2}>Butuh Website?</h2>
        <p>Chat aja, diskusi gratis dulu 👇</p>
        <a href="https://wa.me/62[85135056533]" style={styles.btn}>Chat via WhatsApp</a>
      </section>

      <footer style={styles.footer}>
        © 2026 [Ruhyana] - Tasikmalaya
      </footer>
    </div>
  );
}

const styles = {
  body: {fontFamily: 'Arial, sans-serif', margin: 0, color: '#333', background: '#f9fafb'},
  hero: {textAlign: 'center', padding: '80px 20px', background: 'linear-gradient(135deg, #4F46E5, #06B6D4)', color: 'white'},
  h1: {fontSize: '42px', margin: 0},
  subtitle: {fontSize: '20px', opacity: 0.9},
  desc: {fontSize: '16px', maxWidth: '500px', margin: '20px auto'},
  btn: {display: 'inline-block', padding: '14px 28px', background: 'white', color: '#4F46E5', borderRadius: '8px', textDecoration: 'none', fontWeight: 'bold', marginTop: '20px'},
  section: {padding: '60px 20px', maxWidth: '900px', margin: 'auto', textAlign: 'center'},
  h2: {fontSize: '32px', marginBottom: '30px'},
  skillGrid: {display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(180px, 1fr))', gap: '15px'},
  portoGrid: {display: 'grid', gridTemplateColumns: 'repeat(auto-fit, minmax(250px, 1fr))', gap: '20px'},
  card: {background: 'white', padding: '25px', borderRadius: '12px', boxShadow: '0 4px 12px rgba(0,0,0,0.08)'},
  link: {color: '#4F46E5', textDecoration: 'none', fontWeight: 'bold'},
  footer: {textAlign: 'center', padding: '30px', background: '#1F2937', color: '#9CA3AF', marginTop: '40px'}
};
