# andremoura4560-ship-it.github.io
export default function PortfolioAndreMoura() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-gray-900 to-black text-white font-sans">
      {/* Navbar */}
      <header className="fixed top-0 left-0 w-full bg-black/70 backdrop-blur-md z-50 border-b border-gray-800">
        <nav className="flex justify-between items-center max-w-6xl mx-auto px-6 py-4">
          <h1 className="text-2xl font-bold text-cyan-400">André Moura</h1>
          <ul className="flex gap-6 text-sm text-gray-300">
            <li><a href="#sobre" className="hover:text-cyan-400">Sobre</a></li>
            <li><a href="#experiencia" className="hover:text-cyan-400">Experiência</a></li>
            <li><a href="#formacao" className="hover:text-cyan-400">Formação</a></li>
            <li><a href="#cursos" className="hover:text-cyan-400">Cursos</a></li>
            <li><a href="#habilidades" className="hover:text-cyan-400">Habilidades</a></li>
            <li><a href="#contato" className="hover:text-cyan-400">Contato</a></li>
          </ul>
        </nav>
      </header>

      {/* Hero Section */}
      <section className="flex flex-col justify-center items-center text-center h-screen px-6">
        <h2 className="text-5xl font-extrabold text-cyan-400 mb-4">André da Silva Moura</h2>
        <p className="text-lg text-gray-300 max-w-2xl">
          Profissional com mais de 8 anos de experiência em áreas <span className="text-cyan-400">administrativa, logística e de dados</span>.  
          Apaixonado por tecnologia, análise de processos e otimização de resultados.
        </p>
        <a
          href="#contato"
          className="mt-8 px-6 py-3 bg-cyan-500 text-black font-semibold rounded-full hover:bg-cyan-400 transition"
        >
          Entrar em Contato
        </a>
      </section>

      {/* Sobre Mim */}
      <section id="sobre" className="max-w-5xl mx-auto py-20 px-6">
        <h3 className="text-3xl font-semibold text-cyan-400 mb-6">Sobre Mim</h3>
        <p className="text-gray-300 leading-relaxed">
          Sou um profissional versátil com sólida experiência em setores administrativos, logísticos e de atendimento.
          Tenho habilidades em ferramentas como <span className="text-cyan-400">Power BI, Python, Google Sheets e ERP</span>,
          aplicadas à criação de relatórios, análise de dados e otimização de processos empresariais.  
          Busco constantemente aprimorar meu conhecimento e contribuir com soluções estratégicas e tecnológicas.
        </p>
      </section>

      {/* Experiência */}
      <section id="experiencia" className="bg-gray-800/30 py-20 px-6">
        <div className="max-w-5xl mx-auto">
          <h3 className="text-3xl font-semibold text-cyan-400 mb-6">Experiência Profissional</h3>
          <div className="space-y-8">
            <div>
              <h4 className="text-xl font-semibold">Ultra Service Logística e Gestão de Pessoas Eireli</h4>
              <p className="text-gray-400">Auxiliar Administrativo | 04/2022 - Atual</p>
              <ul className="list-disc list-inside text-gray-300 mt-2">
                <li>Criação e gerenciamento de relatórios e dashboards (Excel, Power BI).</li>
                <li>Planejamento de rotas e prestação de contas.</li>
                <li>Suporte de campo a técnicos e clientes.</li>
                <li>Gestão de arquivos físicos e digitais, expedição e controle de cargas.</li>
              </ul>
            </div>
            <div>
              <h4 className="text-xl font-semibold">Pró-Saúde</h4>
              <p className="text-gray-400">Copeiro Hospitalar | 11/2017 - 10/2021</p>
              <ul className="list-disc list-inside text-gray-300 mt-2">
                <li>Atendimento aos usuários e suporte operacional.</li>
                <li>Controle de planilhas e higienização de ambientes.</li>
              </ul>
            </div>
            <div>
              <h4 className="text-xl font-semibold">AAP Instalação e Manutenção LTDA</h4>
              <p className="text-gray-400">Assentador de Canalização | 09/2015 - 06/2016</p>
              <ul className="list-disc list-inside text-gray-300 mt-2">
                <li>Instalação de redes hidráulicas e sistemas de incêndio.</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      {/* Formação */}
      <section id="formacao" className="max-w-5xl mx-auto py-20 px-6">
        <h3 className="text-3xl font-semibold text-cyan-400 mb-6">Formação Acadêmica</h3>
        <div className="space-y-6 text-gray-300">
          <div>
            <h4 className="text-lg font-semibold">Tecnologia em Logística</h4>
            <p>Centro Universitário Unifatecie | 2025 – 2027</p>
          </div>
          <div>
            <h4 className="text-lg font-semibold">Sistemas de Informação</h4>
            <p>Centro Universitário Unifatecie | 2025 – 2028</p>
          </div>
        </div>
      </section>

      {/* Cursos */}
      <section id="cursos" className="bg-gray-800/30 py-20 px-6">
        <div className="max-w-5xl mx-auto">
          <h3 className="text-3xl font-semibold text-cyan-400 mb-6">Cursos e Certificações</h3>
          <ul className="grid md:grid-cols-2 gap-4 text-gray-300">
            <li>Gestão de Mapeamento de Competências – UNINTER (60h)</li>
            <li>Comunicação nas Organizações – UNINTER (60h)</li>
            <li>Inglês Intermediário – UNINTER (42h)</li>
            <li>Logística Integrada – SEST SENAT (20h)</li>
            <li>Gestão de Pessoas – SEST SENAT (20h)</li>
            <li>Administração de Terminais Portuários – SEST SENAT (20h)</li>
            <li>Controle de Estoques – SEST SENAT (20h)</li>
            <li>Imersão Power BI – Microsoft MVP (8h)</li>
            <li>Jornada Python – Hashtag Treinamentos (8h)</li>
            <li>Power BI para Business Intelligence – DSA (72h)</li>
          </ul>
        </div>
      </section>

      {/* Habilidades */}
      <section id="habilidades" className="max-w-5xl mx-auto py-20 px-6">
        <h3 className="text-3xl font-semibold text-cyan-400 mb-6">Habilidades Técnicas e Pessoais</h3>
        <div className="grid md:grid-cols-2 gap-6 text-gray-300">
          <ul className="list-disc list-inside">
            <li>Power BI, Excel, Google Sheets, ERP, Python</li>
            <li>Gestão de rotas, estoques e relatórios</li>
            <li>Controle de processos administrativos</li>
          </ul>
          <ul className="list-disc list-inside">
            <li>Comunicação clara e empática</li>
            <li>Trabalho em equipe e adaptabilidade</li>
            <li>Foco em resultados e aprendizado contínuo</li>
          </ul>
        </div>
      </section>

      {/* Contato */}
      <section id="contato" className="bg-gray-900 py-20 px-6 text-center border-t border-gray-800">
        <h3 className="text-3xl font-semibold text-cyan-400 mb-6">Entre em Contato</h3>
        <p className="text-gray-300 mb-4">📞 (93) 98420-3714</p>
        <p className="text-gray-300 mb-4">📧 andremoura4560@icloud.com</p>
        <a
          href="https://www.linkedin.com/in/andré-da-silva-moura-22b1b3234"
          target="_blank"
          className="text-cyan-400 hover:underline"
        >
          LinkedIn: /andré-da-silva-moura-22b1b3234
        </a>
        <p className="mt-8 text-sm text-gray-500">© 2025 André Moura — Desenvolvido com tecnologia e propósito 🚀</p>
      </section>
    </div>
  );
}
