
<a name="top"></a>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1F1B16,100:B08D4F&amp;height=205&amp;section=header&amp;text=Thanusha%20M&amp;fontSize=58&amp;fontColor=F7EBD3&amp;fontAlignY=36&amp;desc=Software%20Engineer%20%7C%20Full-Stack%20Developer%20%7C%20AI%20Engineer&amp;descSize=17&amp;descAlignY=59" width="100%" alt="Thanusha M — Software Engineer, Full-Stack Developer and AI Engineer" />

<h2>Building intelligent software for real-world problems.</h2>

<p>Full-stack applications &nbsp;·&nbsp; Backend systems &nbsp;·&nbsp; Applied AI &amp; ML</p>

<p>MCA, Presidency University &nbsp;·&nbsp; CGPA 8.64 &nbsp;·&nbsp; Bengaluru, India</p>

<a href="https://thanushaa-portfolio.vercel.app/"><img src="https://img.shields.io/badge/PORTFOLIO-1F1B16?style=for-the-badge&amp;logo=vercel&amp;logoColor=D4AF70" alt="Portfolio" /></a>
<a href="https://thanushaa-portfolio.vercel.app/resume/Thanusha_M_Resume.pdf"><img src="https://img.shields.io/badge/RESUME-B08D4F?style=for-the-badge&amp;logoColor=white" alt="Resume" /></a>
<a href="https://www.linkedin.com/in/thanusha2233"><img src="https://img.shields.io/badge/LINKEDIN-1F1B16?style=for-the-badge&amp;logo=linkedin&amp;logoColor=D4AF70" alt="LinkedIn" /></a>
<a href="mailto:thanushamanjunath2233@gmail.com"><img src="https://img.shields.io/badge/EMAIL-1F1B16?style=for-the-badge&amp;logo=gmail&amp;logoColor=D4AF70" alt="Email" /></a>

<br/><br/>

<a href="#about-me"><b>About</b></a> &nbsp; / &nbsp;
<a href="#featured-projects"><b>Projects</b></a> &nbsp; / &nbsp;
<a href="#tech-stack"><b>Tech stack</b></a> &nbsp; / &nbsp;
<a href="#experience"><b>Experience</b></a> &nbsp; / &nbsp;
<a href="#certifications-and-achievements"><b>Credentials</b></a> &nbsp; / &nbsp;
<a href="#engineering-in-practice"><b>Engineering</b></a>

</div>

---

## About me

I'm a software engineer and MCA graduate with hands-on internship experience in software development, data engineering workflows, and analytics. I enjoy building applications from the user interface to the backend, and integrating machine learning and generative AI where they solve a meaningful problem.

| Software engineering | Applied intelligence | Data and cloud |
| :--- | :--- | :--- |
| REST APIs, full-stack applications, database design | RAG, hybrid retrieval, computer vision, explainable AI | Python, SQL, data processing, AWS, Docker |

**Currently exploring:** scalable backend architecture, distributed systems, and efficient AI-powered applications.

**Open to:** full-time software engineering, full-stack, backend, and AI engineering opportunities.

---

## Featured projects

### EnterpriseIQ — Enterprise Knowledge Assistant

<img src="https://img.shields.io/badge/FLAGSHIP_PROJECT-B08D4F?style=flat-square" alt="Flagship project" /> <img src="https://img.shields.io/badge/GENERATIVE_AI-1F1B16?style=flat-square" alt="Generative AI" />

**Making internal knowledge searchable, useful, and verifiable.**

A retrieval-augmented generation assistant designed to answer questions from enterprise documents. Rather than relying entirely on a language model's internal knowledge, it retrieves relevant passages and returns answers grounded in source material with inline page citations.

```mermaid
flowchart LR
    A[Documents] --> B[Parsing and chunking]
    B --> C[(Vector and keyword index)]
    Q[User question] --> D[Hybrid retrieval]
    C --> D
    D --> E[LLM with retrieved context]
    E --> F[Answer with citations]
```

| Technical highlights | What they enable |
| :--- | :--- |
| Hybrid semantic and BM25 retrieval | Find relevant context using both meaning and keywords |
| pgvector and embeddings | Search document chunks by semantic similarity |
| Retrieval-grounded generation | Provide answers informed by retrieved material |
| Inline page citations | Let users trace responses to source documents |

**Stack:** `Python` · `RAG` · `LLMs` · `pgvector` · `BM25` · `Embeddings`

[**View repository**](https://github.com/Thanushaa22/EnterpriseIQ) &nbsp; | &nbsp; [**Explore live demo**](https://enterprise-iq.onrender.com)

---

### Deepfake Detection — Explainable Computer Vision

**Detecting manipulated images while making model decisions more interpretable.**

A deep learning image classification application using EfficientNet-B0 and Grad-CAM. The application displays a prediction alongside a heatmap highlighting image regions that influenced the model.

```mermaid
flowchart LR
    A[Image upload] --> B[Preprocessing]
    B --> C[EfficientNet-B0]
    C --> D[Classification]
    C --> E[Grad-CAM]
    D --> F[User-facing result]
    E --> F
```

- PyTorch-based deep learning model and a Flask web interface.
- Visual explanation of model predictions through Grad-CAM.
- Image preprocessing, inference, and result visualization in one workflow.

**Stack:** `Python` · `PyTorch` · `EfficientNet-B0` · `Grad-CAM` · `Flask`

[**View repository**](https://github.com/Thanushaa22/AI-Based-Deepfake-Detection)

---

### More selected work

<table>
<tr>
<td width="50%" valign="top">

<h3>Urban Nexus AI</h3>

<p><strong>Smart City Intelligence Platform</strong></p>

<p>A geospatial dashboard combining map layers, city data, and predictive alerts to help users interpret urban conditions.</p>

<p><b>Engineering focus</b></p>

<ul>
<li>Interactive geospatial visualization</li>
<li>REST API and relational database integration</li>
<li>Predictive alerts within a unified interface</li>
</ul>

<p><code>React</code> <code>Node.js</code> <code>Express</code> <code>MySQL</code> <code>Leaflet</code></p>

<p><a href="https://github.com/Thanushaa22/Urban-Nexus"><b>Repository</b></a> &nbsp; | &nbsp; <a href="https://urban-nexus-deploy.vercel.app/"><b>Live demo</b></a></p>

</td>
<td width="50%" valign="top">

<h3>Maison Luxe</h3>

<p><strong>Luxury E-Commerce Experience</strong></p>

<p>A responsive storefront that combines premium visual design with interactive shopping functionality.</p>

<p><b>Engineering focus</b></p>

<ul>
<li>Reusable React interface components</li>
<li>Product browsing and shopping bag state</li>
<li>Responsive layouts and web deployment</li>
</ul>

<p><code>React</code> <code>JavaScript</code> <code>Vercel</code></p>

<p><a href="https://github.com/Thanushaa22/Maison_Luxe_Ecommerce"><b>Repository</b></a> &nbsp; | &nbsp; <a href="https://maison-luxe-ecommerce.vercel.app"><b>Live demo</b></a></p>

</td>
</tr>
</table>

<div align="center">
<a href="https://github.com/Thanushaa22?tab=repositories"><b>Explore all repositories</b></a>
</div>

---

## Tech stack

| Specialization | Technologies |
| :--- | :--- |
| **Programming** | Java, Python, JavaScript, TypeScript, SQL |
| **Frontend** | React, HTML, CSS, Tailwind CSS, Bootstrap, Vite |
| **Backend** | Node.js, Express, Flask, FastAPI, Spring Boot (basics), REST APIs |
| **Databases** | MySQL, PostgreSQL / pgvector, MongoDB, Firebase |
| **AI and ML** | PyTorch, TensorFlow, scikit-learn, OpenCV, RAG, NLP, embeddings |
| **Cloud and DevOps** | AWS, Docker, GitHub Actions, Linux |
| **Data and Analytics** | Pandas, NumPy, Power BI, Tableau |
| **Development tools** | Git, GitHub, VS Code, Postman, npm, Maven |

<details>
<summary><b>Core computer science and engineering foundations</b></summary>

<br/>

Object-oriented programming · Data structures and algorithms · Database design · API design · SDLC · Software testing and debugging · Agile development

</details>

---

## Experience

### Mphasis Limited

**Associate Software Engineer Intern** &nbsp; | &nbsp; February – May 2026

- Worked on Python-based data processing, validation, and analytical workflows.
- Developed interactive Power BI dashboards to support business reporting.
- Contributed to identifying business trends and improving reporting efficiency.
- Collaborated within Agile development teams.

### iStudio

**Data Analyst Intern** &nbsp; | &nbsp; June – September 2025 &nbsp; | &nbsp; Remote

- Developed SQL and Python data workflows.
- Created analytical dashboards and visualizations.
- Optimized reporting and data retrieval processes.

### Orion Web Service Pvt. Ltd.

**Web Developer Intern** &nbsp; | &nbsp; March – April 2024

- Contributed to web development, API integration, and database connectivity.
- Assisted with debugging, testing, and website performance improvements.

### Education

| Qualification | Institution | Result |
| :--- | :--- | :--- |
| MCA, 2024–2026 | Presidency University, Bengaluru | 8.64 CGPA |
| BCA, 2021–2024 | University of Mysore | 85%, Distinction |

---

## Certifications and achievements

| Cloud &amp; AI | Data &amp; Machine Learning |
| :--- | :--- |
| AWS Certified Cloud Practitioner | Deloitte Data Analytics Job Simulation |
| Oracle Cloud Infrastructure AI Foundations | CodeSignal Machine Learning Model Development |
| Oracle AI Vector Search | Intel AI Aware and AI Appreciate |

**Innovation and open source**

- **Anveshana Innovation Challenge** — award recipient and finalist; JeevanRakshak drone project.
- **Smart India Hackathon** — qualified for the internal round.
- **Hacktoberfest** — open-source contributor.

---

## Engineering in practice

I approach software development as an end-to-end process, connecting the problem being solved to the technical decisions, implementation, and user experience.

```mermaid
flowchart LR
    A[Understand the problem] --> B[Design architecture]
    B --> C[Build and integrate]
    C --> D[Test and validate]
    D --> E[Deploy and iterate]
    E -. Feedback .-> A
```

| Engineering principle | Where I apply it |
| :--- | :--- |
| **Build for clarity** | Modular interfaces and REST API-based applications |
| **Make AI explainable** | Source citations in EnterpriseIQ and Grad-CAM in deepfake detection |
| **Turn data into decisions** | Business dashboards and geospatial intelligence |
| **Think beyond the prototype** | Database integration, containerization, testing, and deployment |

---

<div align="center">

<h2>Let's build something meaningful.</h2>

<p>Interested in software engineering, backend development, AI-powered products, and meaningful collaborations.</p>

<a href="mailto:thanushamanjunath2233@gmail.com"><b>Get in touch</b></a> &nbsp; / &nbsp;
<a href="https://www.linkedin.com/in/thanusha2233"><b>Connect on LinkedIn</b></a> &nbsp; / &nbsp;
<a href="https://thanushaa-portfolio.vercel.app/"><b>View portfolio</b></a>

<br/><br/>

<a href="#top">Back to top</a>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1F1B16,100:B08D4F&amp;height=90&amp;section=footer" width="100%" alt="" />

</div>
