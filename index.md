---
permalink: /
author_profile: true
---

I am a <strong style="color: #8B0000;">Causal AI researcher</strong> working at the intersection of <strong style="color: #8B0000;">causal inference, machine learning, and AI for precision health</strong>. I develop mechanism-informed causal AI methods to study complex biomedical and real-world data and better understand variation in health outcomes.  

I am a Postdoctoral Scholar in the Department of Surgery at Stanford University School of Medicine, where my current work compares metabolic and bariatric surgery with GLP-1 receptor agonist therapy for obesity. I received my PhD in Economics, with a focus in Machine Learning, from the Norwegian University of Science and Technology in 2023, and previously held research and teaching positions at Caltech and at Yale University, where I remain a Research Affiliate. I also serve as a Nordic Co-Editor of the *Scandinavian Journal of Public Health* and an Associate Editor of *Biometrics*. I am on the 2026–2027 academic job market.


<ul class="profile-links">
  <li><a href="mailto:congc@stanford.edu"><i class="fas fa-envelope" aria-hidden="true"></i>Email</a></li>
  <li><a href="https://scholar.google.com/citations?user=KoFMlFQAAAAJ&amp;hl=en" target="_blank" rel="noopener"><i class="ai ai-google-scholar" aria-hidden="true"></i>Google Scholar</a></li>
  <li><a href="https://orcid.org/0000-0001-8289-1705" target="_blank" rel="noopener"><i class="ai ai-orcid" aria-hidden="true"></i>ORCID</a></li>
  <li><a href="https://github.com/congca0" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i>GitHub (congca0)</a></li>
  <li><a href="https://github.com/congca" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i>GitHub (congca)</a></li>
  <li><a href="https://www.linkedin.com/in/cong-cao-70068839b" target="_blank" rel="noopener"><i class="fab fa-linkedin" aria-hidden="true"></i>LinkedIn</a></li>
</ul>

---

<style>
.profile-links {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 1.2em 0 0;
  padding: 0;
  list-style: none;
}
.profile-links li { margin: 0; }
.profile-links a {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 7px 14px;
  border: 1px solid #E6C7C7;
  border-radius: 20px;
  background: #ffffff;
  color: #8C1515;
  font-size: 14px;
  font-weight: 600;
  line-height: 1.2;
  text-decoration: none;
  transition: background 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}
.profile-links a:hover {
  background: #8C1515;
  border-color: #8C1515;
  color: #ffffff;
}
.profile-links a:focus-visible {
  outline: 2px solid #8C1515;
  outline-offset: 3px;
}
.profile-links i { font-size: 15px; }
.journey {
  width: 100%;
  max-width: 1200px;
  margin: 10px auto 60px;
  font-family:
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    Roboto,
    Helvetica,
    Arial,
    sans-serif;
}

.journey-intro {
  max-width: 900px;
  margin: 0 auto 45px;
  text-align: left;
}

.journey-intro h2 {
  margin-bottom: 14px;
  color: #8C1515;
  font-size: 30px;
  font-weight: 700;
}

.journey-intro p {
  margin: 0;
  color: #4F4F4F;
  font-size: 17px;
  line-height: 1.75;
}

.timeline-wrapper {
  width: 100%;
  overflow-x: auto;
  overflow-y: visible;
  padding: 35px 0 15px;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: thin;
}

.timeline {
  position: relative;
  min-width: 1120px;
  padding: 0 35px;
  display: flex;
  justify-content: space-between;
}

.timeline::before {
  content: "";
  position: absolute;
  left: 60px;
  right: 60px;
  top: 125px;
  height: 4px;
  background: #D8B4B4;
  border-radius: 10px;
}

.timeline-progress {
  position: absolute;
  left: 60px;
  top: 125px;
  width: 0;
  height: 4px;
  background: #8C1515;
  border-radius: 10px;
  transition:
    width 0.55s cubic-bezier(
      0.22,
      1,
      0.36,
      1
    );
  z-index: 1;
}

.timeline-item {
  position: relative;
  width: 120px;
  flex-shrink: 0;
  text-align: center;
  cursor: pointer;
  z-index: 3;
}

.click-here {
  display: inline-block;
  margin-bottom: 9px;
  padding: 4px 10px;
  border-radius: 20px;
  background: #F9EEEE;
  border: 1px solid #E6C7C7;
  color: #8C1515;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.2px;
  opacity: 0.72;
  transform: translateY(0);
  transition: all 0.25s ease;
  animation: clickPulse 2.4s ease-in-out infinite;
}

.timeline-item:nth-child(3) .click-here {
  animation-delay: 0.2s;
}

.timeline-item:nth-child(4) .click-here {
  animation-delay: 0.4s;
}

.timeline-item:nth-child(5) .click-here {
  animation-delay: 0.6s;
}

.timeline-item:nth-child(6) .click-here {
  animation-delay: 0.8s;
}

.timeline-item:nth-child(7) .click-here {
  animation-delay: 1s;
}

.timeline-item:nth-child(8) .click-here {
  animation-delay: 1.2s;
}

.timeline-item:hover .click-here {
  background: #8C1515;
  border-color: #8C1515;
  color: #ffffff;
  opacity: 1;
  transform: translateY(-3px) scale(1.05);
  box-shadow:
    0 5px 14px
    rgba(140, 21, 21, 0.20);
  animation: none;
}

.timeline-item.active .click-here {
  background: #8C1515;
  border-color: #8C1515;
  color: #ffffff;
  opacity: 1;
  box-shadow:
    0 5px 16px
    rgba(140, 21, 21, 0.22);
  animation: none;
}

@keyframes clickPulse {
  0%,
  100% {
    opacity: 0.62;
    transform: translateY(0);
  }

  50% {
    opacity: 1;
    transform: translateY(-2px);
  }
}

.timeline-label {
  height: 58px;
}

.timeline-place {
  color: #333333;
  font-size: 17px;
  font-weight: 700;
  line-height: 1.25;
  white-space: nowrap;
}

.timeline-field {
  margin-top: 6px;
  color: #777777;
  font-size: 13px;
  line-height: 1.3;
}

.timeline-item.active .timeline-place {
  color: #8C1515;
}

.timeline-item.active .timeline-field {
  color: #8C1515;
}

.timeline-dot {
  position: relative;
  width: 18px;
  height: 18px;
  margin: 25px auto 0;
  background: #C9A3A3;
  border: 4px solid #ffffff;
  border-radius: 50%;
  box-shadow:
    0 0 0 2px #C9A3A3;
  transition: all 0.3s ease;
}

.timeline-item:hover .timeline-dot {
  background: #A85C5C;
  box-shadow:
    0 0 0 3px #A85C5C;
  transform: scale(1.15);
}

.timeline-item.active .timeline-dot {
  background: #8C1515;
  box-shadow:
    0 0 0 4px #8C1515,
    0 0 22px
    rgba(140, 21, 21, 0.28);
  transform: scale(1.2);
}

.journey-card {
  margin: 40px 35px 0;
  padding: 30px 38px;
  min-height: 145px;
  background:
    linear-gradient(
      135deg,
      #FBF5F5 0%,
      #ffffff 100%
    );
  border: 1px solid #E1CACA;
  border-radius: 20px;
  box-shadow:
    0 8px 28px
    rgba(80, 40, 40, 0.07);
  transition:
    opacity 0.2s ease,
    transform 0.2s ease;
}

.journey-card.fade {
  opacity: 0;
  transform: translateY(8px);
}

.journey-title {
  margin: 0;
  color: #8C1515;
  font-size: 27px;
  line-height: 1.25;
  font-weight: 700;
}

.journey-field {
  margin-top: 8px;
  color: #8C1515;
  font-size: 17px;
  line-height: 1.4;
  font-weight: 500;
}

.journey-description {
  margin-top: 15px;
  margin-bottom: 0;
  color: #4F4F4F;
  font-size: 16px;
  line-height: 1.7;
}

@media (max-width: 700px) {

  .journey {
    margin-left: -10px;
    margin-right: -10px;
  }

  .journey-intro {
    padding: 0 15px;
  }

  .journey-intro h2 {
    font-size: 27px;
  }

  .journey-intro p {
    font-size: 16px;
  }

  .timeline-wrapper {
    width: calc(100% + 20px);
    margin-left: -10px;
  }

  .journey-card {
    margin-left: 15px;
    margin-right: 15px;
    padding: 25px;
  }

  .journey-title {
    font-size: 24px;
  }

  .journey-description {
    font-size: 15px;
  }

}
</style>


<div class="journey">

  <div class="journey-intro">

    <h2>My Journey</h2>

    <p>
      My work focuses on understanding why health outcomes and treatment responses differ across people. Over time, I have worked across healthcare, genomics, environmental health, economics, machine learning, AI, and biostatistics. These experiences have shaped my current work in Mechanism-Informed Causal AI for Precision Medicine.
    </p>

  </div>


  <div class="timeline-wrapper">

    <div
      class="timeline"
      id="academicTimeline"
    >

      <div
        class="timeline-progress"
        id="timelineProgress"
      ></div>


      <!-- CHINA -->

      <div
        class="timeline-item"
        data-title="China"
        data-field="Environment"
        data-description="Growing up in a major coal-producing region of China first made me aware of how environmental conditions can affect human health. This became an early motivation for my later work in environmental health."
      >

        <div class="click-here">
          Click here
        </div>

        <div class="timeline-label">

          <div class="timeline-place">
            China
          </div>

          <div class="timeline-field">
            Environment
          </div>

        </div>

        <div class="timeline-dot"></div>

      </div>


      <!-- MEDTECH -->

      <div
        class="timeline-item"
        data-title="MedTech"
        data-field="Healthcare"
               data-description="My undergraduate thesis measured swertiamarin in a Yunnan medicinal herb by HPLC — not a great party topic, but it taught me to respect a decimal point. In the medical device industry, I later led development of an RFID-based system tracking operating room workflows, my first taste of real-world clinical data that doesn't behave."
      >

        <div class="click-here">
          Click here
        </div>

        <div class="timeline-label">

          <div class="timeline-place">
            MedTech
          </div>

          <div class="timeline-field">
            Healthcare
          </div>

        </div>

        <div class="timeline-dot"></div>

      </div>


      <!-- HELMHOLTZ -->

      <div
        class="timeline-item"
        data-title="Helmholtz Centre"
        data-field="Machine Learning"
        data-description="At the Helmholtz Centre for Infection Research, I used machine learning to hunt for herpes zoster biomarkers. This, not the herb, is the real origin story of my machine learning habit."
      >

        <div class="click-here">
          Click here
        </div>

        <div class="timeline-label">

          <div class="timeline-place">
            Helmholtz Centre
          </div>

          <div class="timeline-field">
            Machine Learning
          </div>

        </div>

        <div class="timeline-dot"></div>

      </div>


      <!-- GÖTTINGEN -->

      <div
        class="timeline-item"
        data-title="Göttingen"
        data-field="Genomics"
        data-description="At University Medical Center Göttingen, I worked with sequencing and transcriptomic data, adding genomics to my toolkit and gaining my first experience with high-dimensional biological data."
      >

        <div class="click-here">
          Click here
        </div>

        <div class="timeline-label">

          <div class="timeline-place">
            Göttingen
          </div>

          <div class="timeline-field">
            Genomics
          </div>

        </div>

        <div class="timeline-dot"></div>

      </div>


      <!-- NTNU -->

      <div
        class="timeline-item"
        data-title="NTNU, Norway"
        data-field="Economics + ML"
        data-description="During my Ph.D., I combined economics, machine learning, and causal methods to study environmental exposures, transportation, and population health. This work led to publications on air pollution, weather, traffic, and health using large-scale longitudinal data."
      >

        <div class="click-here">
          Click here
        </div>

        <div class="timeline-label">

          <div class="timeline-place">
            NTNU, Norway
          </div>

          <div class="timeline-field">
            Economics + ML
          </div>

        </div>

        <div class="timeline-dot"></div>

      </div>


      <!-- CALTECH -->

      <div
        class="timeline-item"
        data-title="Caltech"
        data-field="Physics-Based DL"
        data-description="At Caltech, I explored how scientific knowledge and physical principles can be incorporated into deep learning, with applications in environmental and population health."
      >

        <div class="click-here">
          Click here
        </div>

        <div class="timeline-label">

          <div class="timeline-place">
            Caltech
          </div>

          <div class="timeline-field">
            Physics-Based DL
          </div>

        </div>

        <div class="timeline-dot"></div>

      </div>


      <!-- YALE -->

      <div
        class="timeline-item"
        data-title="Yale"
        data-field="Causal AI"
        data-description="At Yale and the VA, I brought together causal inference and AI to study heterogeneous treatment effects using large-scale health data. I also developed multimodal representation-learning approaches integrating clinical, socioeconomic, psychosocial, and biological information."
      >

        <div class="click-here">
          Click here
        </div>

        <div class="timeline-label">

          <div class="timeline-place">
            Yale
          </div>

          <div class="timeline-field">
            Causal AI
          </div>

        </div>

        <div class="timeline-dot"></div>

      </div>


      <!-- STANFORD -->

      <div
        class="timeline-item active"
        data-title="Stanford"
        data-field="Mechanism-Informed Causal AI for Precision Medicine"
        data-description="At Stanford, I integrate causal inference, machine learning, and biomedical knowledge to understand variation in treatment response, starting with obesity: who benefits more from metabolic and bariatric surgery or from GLP-1 receptor agonists, and why."
        >

        <div class="click-here">
          Click here
        </div>

        <div class="timeline-label">

          <div class="timeline-place">
            Stanford
          </div>

          <div class="timeline-field">
            Mechanism-Informed Causal AI
          </div>

        </div>

        <div class="timeline-dot"></div>

      </div>

    </div>

  </div>


  <div
    class="journey-card"
    id="journeyCard"
  >

    <h3
      class="journey-title"
      id="journeyTitle"
    >
      Stanford
    </h3>

    <div
      class="journey-field"
      id="journeyField"
    >
      Mechanism-Informed Causal AI
    </div>

    <p
      class="journey-description"
      id="journeyDescription"
    >
      At Stanford, I integrate causal inference, machine learning, and biomedical knowledge to understand variation in treatment response, starting with obesity: who benefits more from metabolic and bariatric surgery or from GLP-1 receptor agonists, and why.
    </p>

  </div>


</div>


<script>
(function () {

  const items =
    document.querySelectorAll(
      ".timeline-item"
    );

  const card =
    document.getElementById(
      "journeyCard"
    );

  const title =
    document.getElementById(
      "journeyTitle"
    );

  const field =
    document.getElementById(
      "journeyField"
    );

  const description =
    document.getElementById(
      "journeyDescription"
    );

  const progress =
    document.getElementById(
      "timelineProgress"
    );


  function updateJourney(
    item,
    index
  ) {

    card.classList.add(
      "fade"
    );

    setTimeout(
      function () {

        title.textContent =
          item.dataset.title;

        field.textContent =
          item.dataset.field;

        description.textContent =
          item.dataset.description;

        card.classList.remove(
          "fade"
        );

      },
      150
    );


    items.forEach(
      function (element) {

        element.classList.remove(
          "active"
        );

      }
    );


    item.classList.add(
      "active"
    );


    const percentage =
      (index /
        (items.length - 1))
      * 100;

    progress.style.width =
      percentage + "%";


    if (window.innerWidth < 700) {
      const wrapper = item.closest(".timeline-wrapper");
      wrapper.scrollTo({
        left: item.offsetLeft - (wrapper.clientWidth - item.offsetWidth) / 2,
        behavior: "smooth"
      });
    }
  }


  items.forEach(
    function (
      item,
      index
    ) {

      item.addEventListener(
        "click",
        function () {

          updateJourney(
            item,
            index
          );

        }
      );

    }
  );


  updateJourney(
    items[7],
    7
  );

})();
</script>




 
