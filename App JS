/**
 * Axis3D Geometry — Interactive 3D Coordinate Geometry Engine & UI Controller
 * Zero external dependencies: custom high-DPI 3D projection & shading renderer.
 */

(() => {
  "use strict";

  // =========================================================================
  // 0. MULTILINGUAL TRANSLATIONS (English, हिंदी, मराठी)
  // =========================================================================

  let currentLang = "en";

  const TRANSLATIONS = {
    en: {
      topbarCredit: "Project by Arya Kaithal & Yash Telgave",
      brandSub: "Geometry",
      navVision: "Our Vision",
      navLab: "3D Lab",
      navFormulas: "Formulas",
      navPractice: "Practice",
      navRating: "Rate & Credits",
      navCta: "Launch 3D Sandbox",
      heroBadge: "Spatial Analytics",
      heroTitle1: "MASTER",
      heroTitle2: "3D SPACE",
      heroTitle3: "NOW",
      heroDesc: "Axis3D delivers intuitive interactive coordinate models and precision analytical geometry tools, connecting you to vectors, planes, and spatial surfaces.",
      heroCta: "Discover Formulas",
      dragOrbit: "Drag to orbit",
      chipOctantsTitle: "8 Zones",
      chipOctantsSub: "Spatial Octants",
      chipAxisTitle: "3-Axis",
      chipAxisSub: "X, Y, Z Precision",
      bentoAtlas: "ATLAS",
      bentoTheorems: "Core Theorems",
      bentoLabTitle: "3D Lab",
      bentoLabSub: "Live Plotter",
      bentoProofs: "Vector Proofs",
      bentoMesh: "Interactive Mesh",
      cardVectors: "Vectors & Planes",
      cardDistance: "Distance &<br />Lines",
      cardSpheres: "Spheres &<br />Octants",
      cardPlanes: "Planes &<br />Angles",
      conceptsBadge: "Foundation of 3D Space",
      conceptsTitle: "How Three Axes Define Every Point",
      conceptsSub: "Three mutually perpendicular axes — X (width), Y (height), and Z (depth) — meet at the origin O(0, 0, 0) and divide space into eight distinct octants.",
      labBadge: "Interactive 3D Lab",
      labTitle: "Visualize & Compute in Real Time",
      tabVectors: "Vectors & Points",
      tabDistance: "Distance & Lines",
      tabPlanes: "Planes & Angles",
      tabSphere: "Spheres & Octants",
      axisX: "X-Axis",
      axisY: "Y-Axis",
      axisZ: "Z-Axis",
      resetView: "Reset View",
      autoRotateOn: "Auto-Rotate: On",
      autoRotateOff: "Auto-Rotate: Off",
      gestureTip: "Drag to orbit • Scroll or pinch to zoom",
      formulasBadge: "Analytical Reference",
      formulasTitle: "Essential 3D Coordinate Formulas",
      formulasSub: "Every core theorem from Euclidean distance to plane intersections, formatted for quick mastery on desktop and mobile.",
      f1Tag: "Distance",
      f1Title: "Distance Between Two Points",
      f1Desc: "Measures the straight-line Euclidean length between P(x₁, y₁, z₁) and Q(x₂, y₂, z₂) across all three spatial dimensions.",
      f2Tag: "Division",
      f2Title: "Section & Midpoint Formula",
      f2Desc: "Finds point R dividing segment PQ internally in ratio m : n. When m = n = 1, it yields the midpoint M.",
      f3Tag: "Orientation",
      f3Title: "Direction Cosines & Identity",
      f3Desc: "Cosines of angles made by a directed vector with +X, +Y, and +Z axes uniquely specify its 3D direction.",
      f4Tag: "Lines",
      f4Title: "Symmetric Line Equation",
      f4Desc: "Defines a 3D line passing through (x₁, y₁, z₁) parallel to direction ratios ⟨a, b, c⟩.",
      f5Tag: "Planes",
      f5Title: "General Equation of a Plane",
      f5Desc: 'Represents a flat 2D surface in 3D space whose normal vector is <span class="vec-sym">n</span> = A<span class="vec-hat">i</span> + B<span class="vec-hat">j</span> + C<span class="vec-hat">k</span>.',
      f6Tag: "Spheres",
      f6Title: "Standard Equation of a Sphere",
      f6Desc: "Locus of all points in 3D space at fixed radius r from center C(h, k, l).",
      quizBadge: "Quick Check",
      quizTitle: "Test Your 3D Intuition",
      quizSub: "Solve bite-sized coordinate geometry problems to sharpen your spatial reasoning.",
      quizScoreLabel: "Score",
      ratingBadge: "Community Feedback",
      ratingTitle: "Rate This 3D Geometry Project",
      ratingSub: "Tap a star to share your 5-star rating for this interactive learning experience.",
      ratingPlaceholder: "Optional quick feedback...",
      ratingSubmit: "Submit Rating",
      ratingCount: "Based on {n} ratings",
      ratingNeedStar: "Please select 1 to 5 stars first.",
      ratingThanks: "Thank you for your {s}-star rating!",
      creditsBadge: "Project Credits",
      creditsTitle: "Built & Hosted With Precision",
      creditProjectMode: "Project Made By",
      creditCreators: "Creators",
      creditHoster: "Hosted By (Hoster)",
      creditsNote: "Available in English, हिंदी (Hindi), and मराठी (Marathi) for desktop and mobile learners.",
      footerCredit: "Project made by Arya Kaithal & Yash Telgave • Hosted by Arya Kaithal",
      footerHome: "Home",
      footerOctants: "Octants",
      ctrlVecTitle: "Position Vector P(x, y, z)",
      ctrlDistTitle: "Points A & B + Section Ratio m:n",
      ctrlPlaneTitle: "Plane Equation: Ax + By + Cz = D",
      ctrlSphereTitle: "Sphere Center C(h, k, l) & Radius r",
      lblX: "X Coord",
      lblY: "Y Coord",
      lblZ: "Z Coord",
      lblCoeffA: "Coeff A",
      lblCoeffB: "Coeff B",
      lblCoeffC: "Coeff C",
      lblConstD: "Const D",
      lblCenterH: "Center h",
      lblCenterK: "Center k",
      lblCenterL: "Center l",
      lblRadius: "Radius r",
      lblRatioM: "Ratio m",
      lblRatioN: "Ratio n",
      roVectorOP: "Vector OP",
      roMagnitude: "Magnitude |OP|",
      roDirCosines: "Direction Cosines (l, m, n)",
      roRegion: "Spatial Region",
      roEuclidDist: "Euclidean Distance",
      roDirRatios: "Direction Ratios",
      roSectionPt: "Section Point R",
      roNormalVec: 'Normal Vector <span class="vec-sym">n</span>',
      roOriginDist: "Distance from Origin",
      roIntercepts: "Axis Intercepts (x, y, z)",
      roSurfArea: "Surface Area (4πr²)",
      roVolume: "Volume (4/3 πr³)",
      roCartesian: "Cartesian Equation",
      units: "units",
      sqUnits: "sq u",
      cuUnits: "cu u",
      undef: "Undefined",
      onAxis: "On Axis / Coordinate Plane",
      qProgress: "Question {i} of {t}",
      qNext: "Next Question",
      qRestart: "Restart Quiz",
      qCorrect: "Correct!",
      qWrong: "Not quite.",
      octantLabel: "Octant",
      octantDescs: [
        "All three coordinates positive.",
        "Negative X, positive Y and Z.",
        "Negative X & Y, positive Z.",
        "Positive X & Z, negative Y.",
        "Positive X & Y, negative Z.",
        "Negative X & Z, positive Y.",
        "All three coordinates negative.",
        "Positive X, negative Y and Z.",
      ],
      quizItems: [
        {
          q: "Which octant contains the point P(−4, 2, −5)?",
          options: ["Octant II", "Octant VI", "Octant VII", "Octant IV"],
          answer: 1,
          explain: "Since x < 0, y > 0, and z < 0, the signs are (−, +, −), which is Octant VI.",
        },
        {
          q: "What is the Euclidean distance from O(0, 0, 0) to P(2, 3, 6)?",
          options: ["6 units", "7 units", "9 units", "11 units"],
          answer: 1,
          explain: "d = √(2² + 3² + 6²) = √(4 + 9 + 36) = √49 = 7 units.",
        },
        {
          q: "If a line has direction cosines (l, m, n), what is the value of l² + m² + n²?",
          options: ["0", "1", "2", "3"],
          answer: 1,
          explain: "Direction cosines satisfy the fundamental unit-vector identity l² + m² + n² = 1.",
        },
        {
          q: "What is a normal vector to the plane 3x − 4y + 5z = 12?",
          options: ["⟨3, −4, 5⟩", "⟨3, 4, 12⟩", "⟨−4, 5, 12⟩", "⟨1, 1, 1⟩"],
          answer: 0,
          explain: "For Ax + By + Cz = D, the normal vector coefficients are directly ⟨A, B, C⟩ = ⟨3, −4, 5⟩.",
        },
      ],
    },
    hi: {
      topbarCredit: "प्रोजेक्ट निर्माता: आर्य कैथल और यश तेलगवे",
      brandSub: "ज्यामिति",
      navVision: "हमारा दृष्टिकोण",
      navLab: "3D लैब",
      navFormulas: "सूत्र",
      navPractice: "अभ्यास",
      navRating: "रेटिंग व श्रेय",
      navCta: "3D सैंडबॉक्स खोलें",
      heroBadge: "त्रि-आयामी विश्लेषण",
      heroTitle1: "सीखें",
      heroTitle2: "3D स्पेस",
      heroTitle3: "अभी",
      heroDesc: "Axis3D आपको इंटरैक्टिव 3D निर्देशांक मॉडल और सटीक विश्लेषणात्मक ज्यामिति टूल देता है, जिससे सदिश, समतल और पृष्ठ आसानी से समझ आते हैं।",
      heroCta: "सूत्र देखें",
      dragOrbit: "घुमाने के लिए खींचें",
      chipOctantsTitle: "8 अष्टांश",
      chipOctantsSub: "स्पेशल ऑक्टेंट्स",
      chipAxisTitle: "3-अक्ष",
      chipAxisSub: "X, Y, Z सटीकता",
      bentoAtlas: "एटलस",
      bentoTheorems: "मुख्य प्रमेय",
      bentoLabTitle: "3D लैब",
      bentoLabSub: "लाइव प्लॉटर",
      bentoProofs: "सदिश प्रमाण",
      bentoMesh: "इंटरैक्टिव मेश",
      cardVectors: "सदिश व समतल",
      cardDistance: "दूरी और<br />रेखाएँ",
      cardSpheres: "गोले और<br />अष्टांश",
      cardPlanes: "समतल और<br />कोण",
      conceptsBadge: "3D स्पेस की नींव",
      conceptsTitle: "तीन अक्ष हर बिंदु को कैसे परिभाषित करते हैं",
      conceptsSub: "तीन परस्पर लंबवत अक्ष — X (चौड़ाई), Y (ऊँचाई), और Z (गहराई) — मूल बिंदु O(0, 0, 0) पर मिलते हैं और अंतरिक्ष को आठ अष्टांशों में बाँटते हैं।",
      labBadge: "इंटरैक्टिव 3D लैब",
      labTitle: "रीयल टाइम में देखें और गणना करें",
      tabVectors: "सदिश व बिंदु",
      tabDistance: "दूरी व रेखाएँ",
      tabPlanes: "समतल व कोण",
      tabSphere: "गोले व अष्टांश",
      axisX: "X-अक्ष",
      axisY: "Y-अक्ष",
      axisZ: "Z-अक्ष",
      resetView: "व्यू रीसेट",
      autoRotateOn: "ऑटो-रोटेट: चालू",
      autoRotateOff: "ऑटो-रोटेट: बंद",
      gestureTip: "घुमाने के लिए खींचें • ज़ूम के लिए स्क्रॉल/बटन दबाएँ",
      formulasBadge: "विश्लेषणात्मक संदर्भ",
      formulasTitle: "3D निर्देशांक ज्यामिति के मुख्य सूत्र",
      formulasSub: "दूरी सूत्र से लेकर समतल समीकरण तक सभी आवश्यक प्रमेय डेस्कटॉप और मोबाइल पर स्पष्ट रूप में।",
      f1Tag: "दूरी",
      f1Title: "दो बिंदुओं के बीच की दूरी",
      f1Desc: "तीनों आयामों में P(x₁, y₁, z₁) और Q(x₂, y₂, z₂) के बीच की सीधी यूक्लिडियन लंबाई मापता है।",
      f2Tag: "विभाजन",
      f2Title: "विभाजन व मध्यबिंदु सूत्र",
      f2Desc: "रेखाखंड PQ को m : n अनुपात में आंतरिक रूप से विभाजित करने वाला बिंदु R ज्ञात करता है।",
      f3Tag: "दिशा",
      f3Title: "दिक्-कोज्या और सर्वसमिका",
      f3Desc: "+X, +Y और +Z अक्षों के साथ बने कोणों की कोज्या सदिश की 3D दिशा बताती है।",
      f4Tag: "रेखाएँ",
      f4Title: "रेखा का सममित समीकरण",
      f4Desc: "बिंदु (x₁, y₁, z₁) से गुजरने वाली और दिक्-अनुपात ⟨a, b, c⟩ के समानांतर 3D रेखा को दर्शाता है।",
      f5Tag: "समतल",
      f5Title: "समतल का व्यापक समीकरण",
      f5Desc: '3D स्पेस में एक समतल को दर्शाता है जिसका अभिलंब सदिश <span class="vec-sym">n</span> = A<span class="vec-hat">i</span> + B<span class="vec-hat">j</span> + C<span class="vec-hat">k</span> है।',
      f6Tag: "गोला",
      f6Title: "गोले का मानक समीकरण",
      f6Desc: "केंद्र C(h, k, l) से निश्चित त्रिज्या r पर स्थित सभी बिंदुओं का बिंदुपथ।",
      quizBadge: "त्वरित जाँच",
      quizTitle: "अपनी 3D समझ की परीक्षा लें",
      quizSub: "अपनी स्थानिक समझ को निखारने के लिए संक्षिप्त निर्देशांक ज्यामिति प्रश्न हल करें।",
      quizScoreLabel: "अंक",
      ratingBadge: "समुदाय प्रतिक्रिया",
      ratingTitle: "इस 3D ज्यामिति प्रोजेक्ट को रेट करें",
      ratingSub: "इस इंटरैक्टिव प्रोजेक्ट के लिए अपनी 5-स्टार रेटिंग साझा करने के लिए स्टार चुनें।",
      ratingPlaceholder: "वैकल्पिक टिप्पणी लिखें...",
      ratingSubmit: "रेटिंग सबमिट करें",
      ratingCount: "{n} रेटिंग पर आधारित",
      ratingNeedStar: "कृपया पहले 1 से 5 स्टार चुनें।",
      ratingThanks: "आपकी {s}-स्टार रेटिंग के लिए धन्यवाद!",
      creditsBadge: "प्रोजेक्ट श्रेय",
      creditsTitle: "सटीकता के साथ निर्मित व होस्टेड",
      creditProjectMode: "प्रोजेक्ट निर्माता",
      creditCreators: "रचनाकार (Creators)",
      creditHoster: "होस्टर (Hosted By)",
      creditsNote: "डेस्कटॉप और मोबाइल शिक्षार्थियों के लिए English, हिंदी और मराठी में उपलब्ध।",
      footerCredit: "प्रोजेक्ट निर्माता: आर्य कैथल और यश तेलगवे • होस्टर: आर्य कैथल",
      footerHome: "होम",
      footerOctants: "अष्टांश",
      ctrlVecTitle: "स्थिति सदिश P(x, y, z)",
      ctrlDistTitle: "बिंदु A व B + विभाजन अनुपात m:n",
      ctrlPlaneTitle: "समतल समीकरण: Ax + By + Cz = D",
      ctrlSphereTitle: "गोले का केंद्र C(h, k, l) व त्रिज्या r",
      lblX: "X मान",
      lblY: "Y मान",
      lblZ: "Z मान",
      lblCoeffA: "गुणांक A",
      lblCoeffB: "गुणांक B",
      lblCoeffC: "गुणांक C",
      lblConstD: "अचर D",
      lblCenterH: "केंद्र h",
      lblCenterK: "केंद्र k",
      lblCenterL: "केंद्र l",
      lblRadius: "त्रिज्या r",
      lblRatioM: "अनुपात m",
      lblRatioN: "अनुपात n",
      roVectorOP: "सदिश OP",
      roMagnitude: "परिमाण |OP|",
      roDirCosines: "दिक्-कोज्या (l, m, n)",
      roRegion: "अष्टांश क्षेत्र",
      roEuclidDist: "यूक्लिडियन दूरी",
      roDirRatios: "दिक्-अनुपात",
      roSectionPt: "विभाजन बिंदु R",
      roNormalVec: 'अभिलंब सदिश <span class="vec-sym">n</span>',
      roOriginDist: "मूल बिंदु से दूरी",
      roIntercepts: "अक्ष अंतःखंड (x, y, z)",
      roSurfArea: "पृष्ठीय क्षेत्रफल (4πr²)",
      roVolume: "आयतन (4/3 πr³)",
      roCartesian: "कार्तीय समीकरण",
      units: "इकाई",
      sqUnits: "वर्ग इकाई",
      cuUnits: "घन इकाई",
      undef: "अपरिभाषित",
      onAxis: "अक्ष / निर्देशांक समतल पर",
      qProgress: "प्रश्न {i} / {t}",
      qNext: "अगला प्रश्न",
      qRestart: "क्विज़ फिर से शुरू करें",
      qCorrect: "सही जवाब!",
      qWrong: "सही नहीं है।",
      octantLabel: "अष्टांश",
      octantDescs: [
        "तीनों निर्देशांक धनात्मक हैं।",
        "ऋणात्मक X, धनात्मक Y और Z।",
        "ऋणात्मक X और Y, धनात्मक Z।",
        "धनात्मक X और Z, ऋणात्मक Y।",
        "धनात्मक X और Y, ऋणात्मक Z।",
        "ऋणात्मक X और Z, धनात्मक Y।",
        "तीनों निर्देशांक ऋणात्मक हैं।",
        "धनात्मक X, ऋणात्मक Y और Z।",
      ],
      quizItems: [
        {
          q: "बिंदु P(−4, 2, −5) किस अष्टांश में स्थित है?",
          options: ["अष्टांश II", "अष्टांश VI", "अष्टांश VII", "अष्टांश IV"],
          answer: 1,
          explain: "चूँकि x < 0, y > 0 और z < 0, चिह्न (−, +, −) हैं, जो अष्टांश VI है।",
        },
        {
          q: "O(0, 0, 0) से P(2, 3, 6) की दूरी कितनी है?",
          options: ["6 इकाई", "7 इकाई", "9 इकाई", "11 इकाई"],
          answer: 1,
          explain: "d = √(2² + 3² + 6²) = √(4 + 9 + 36) = √49 = 7 इकाई।",
        },
        {
          q: "यदि किसी रेखा की दिक्-कोज्या (l, m, n) है, तो l² + m² + n² का मान क्या होगा?",
          options: ["0", "1", "2", "3"],
          answer: 1,
          explain: "दिक्-कोज्या सदैव l² + m² + n² = 1 का पालन करती है।",
        },
        {
          q: "समतल 3x − 4y + 5z = 12 का अभिलंब सदिश क्या है?",
          options: ["⟨3, −4, 5⟩", "⟨3, 4, 12⟩", "⟨−4, 5, 12⟩", "⟨1, 1, 1⟩"],
          answer: 0,
          explain: "Ax + By + Cz = D के लिए अभिलंब सदिश ⟨A, B, C⟩ = ⟨3, −4, 5⟩ होता है।",
        },
      ],
    },
    mr: {
      topbarCredit: "प्रकल्प निर्माते: आर्य कैथल आणि यश तेलगवे",
      brandSub: "भूमिती",
      navVision: "आमचे ध्येय",
      navLab: "3D लॅब",
      navFormulas: "सूत्रे",
      navPractice: "सराव",
      navRating: "रेटिंग व श्रेय",
      navCta: "3D सँडबॉक्स उघडा",
      heroBadge: "त्रिमितीय विश्लेषण",
      heroTitle1: "समजून घ्या",
      heroTitle2: "3D स्पेस",
      heroTitle3: "आत्ताच",
      heroDesc: "Axis3D तुम्हाला इंटरअॅक्टिव्ह 3D निर्देशक मॉडेल्स आणि अचूक विश्लेषणात्मक भूमिती साधने देते, ज्यामुळे सदिश, प्रतल आणि पृष्ठभाग सहज समजतात.",
      heroCta: "सूत्रे पहा",
      dragOrbit: "फिरवण्यासाठी ड्रॅग करा",
      chipOctantsTitle: "8 अष्टांश",
      chipOctantsSub: "स्पेशल ऑक्टंट्स",
      chipAxisTitle: "3-अक्ष",
      chipAxisSub: "X, Y, Z अचूकता",
      bentoAtlas: "अॅटलस",
      bentoTheorems: "मुख्य प्रमेये",
      bentoLabTitle: "3D लॅब",
      bentoLabSub: "लाइव्ह प्लॉटर",
      bentoProofs: "सदिश सिद्धता",
      bentoMesh: "इंटरअॅक्टिव्ह मेश",
      cardVectors: "सदिश व प्रतल",
      cardDistance: "अंतर आणि<br />रेषा",
      cardSpheres: "गोल आणि<br />अष्टांश",
      cardPlanes: "प्रतल आणि<br />कोन",
      conceptsBadge: "3D अवकाशाचा पाया",
      conceptsTitle: "तीन अक्ष प्रत्येक बिंदू कसा ठरवतात",
      conceptsSub: "तीन परस्पर लंब अक्ष — X (रुंदी), Y (उंची), आणि Z (खोली) — आरंभबिंदू O(0, 0, 0) येथे मिळतात आणि अवकाशाचे आठ अष्टांशांत विभाजन करतात.",
      labBadge: "इंटरअॅक्टिव्ह 3D लॅब",
      labTitle: "रिअल टाइममध्ये पहा आणि मोजा",
      tabVectors: "सदिश व बिंदू",
      tabDistance: "अंतर व रेषा",
      tabPlanes: "प्रतल व कोन",
      tabSphere: "गोल व अष्टांश",
      axisX: "X-अक्ष",
      axisY: "Y-अक्ष",
      axisZ: "Z-अक्ष",
      resetView: "व्ह्यू रीसेट",
      autoRotateOn: "ऑटो-रोटेट: चालू",
      autoRotateOff: "ऑटो-रोटेट: बंद",
      gestureTip: "फिरवण्यासाठी ड्रॅग करा • झूमसाठी स्क्रोल/बटण वापरा",
      formulasBadge: "विश्लेषणात्मक संदर्भ",
      formulasTitle: "3D निर्देशक भूमितीची महत्त्वाची सूत्रे",
      formulasSub: "अंतर सूत्रापासून प्रतल समीकरणापर्यंत सर्व आवश्यक प्रमेये डेस्कटॉप आणि मोबाइलवर सोप्या स्वरूपात.",
      f1Tag: "अंतर",
      f1Title: "दोन बिंदूंमधील अंतर",
      f1Desc: "तीनही परिमाणांमध्ये P(x₁, y₁, z₁) आणि Q(x₂, y₂, z₂) मधील सरळ रेषेतील अंतर मोजते.",
      f2Tag: "विभाजन",
      f2Title: "विभाजन व मध्यबिंदू सूत्र",
      f2Desc: "रेषाखंड PQ ला m : n गुणोत्तरात अंतर्गत विभाजन करणारा बिंदू R शोधते.",
      f3Tag: "दिशा",
      f3Title: "दिशा कोसाइन आणि नित्यसमीकरण",
      f3Desc: "+X, +Y आणि +Z अक्षांशी सदिशाने केलेल्या कोनांचे कोसाइन त्याची 3D दिशा ठरवतात.",
      f4Tag: "रेषा",
      f4Title: "रेषेचे सममित समीकरण",
      f4Desc: "बिंदू (x₁, y₁, z₁) मधून जाणारी आणि दिशा गुणोत्तर ⟨a, b, c⟩ ला समांतर 3D रेषा दर्शवते.",
      f5Tag: "प्रतल",
      f5Title: "प्रतलाचे सामान्य समीकरण",
      f5Desc: '3D अवकाशातील सपाट प्रतल दर्शवते ज्याचा लंब सदिश <span class="vec-sym">n</span> = A<span class="vec-hat">i</span> + B<span class="vec-hat">j</span> + C<span class="vec-hat">k</span> आहे.',
      f6Tag: "गोल",
      f6Title: "गोलाचे प्रमाणित समीकरण",
      f6Desc: "केंद्र C(h, k, l) पासून ठराविक त्रिज्या r अंतरावरील सर्व बिंदूंचा बिंदुपथ.",
      quizBadge: "जलद चाचणी",
      quizTitle: "तुमची 3D समज तपासा",
      quizSub: "तुमचे अवकाशीय ज्ञान तपासण्यासाठी छोटे निर्देशक भूमिती प्रश्न सोडवा.",
      quizScoreLabel: "गुण",
      ratingBadge: "समुदाय अभिप्राय",
      ratingTitle: "या 3D भूमिती प्रकल्पाला रेट करा",
      ratingSub: "या इंटरअॅक्टिव्ह प्रकल्पासाठी तुमचे 5-स्टार रेटिंग देण्यासाठी स्टार निवडा.",
      ratingPlaceholder: "ऐच्छिक प्रतिक्रिया लिहा...",
      ratingSubmit: "रेटिंग सबमिट करा",
      ratingCount: "{n} रेटिंग्जवर आधारित",
      ratingNeedStar: "कृपया आधी 1 ते 5 स्टार निवडा.",
      ratingThanks: "तुमच्या {s}-स्टार रेटिंगबद्दल धन्यवाद!",
      creditsBadge: "प्रकल्प श्रेय",
      creditsTitle: "अचूकतेने निर्मित व होस्ट केलेले",
      creditProjectMode: "प्रकल्प निर्माते",
      creditCreators: "निर्माते (Creators)",
      creditHoster: "होस्टर (Hosted By)",
      creditsNote: "डेस्कटॉप आणि मोबाइल विद्यार्थ्यांसाठी English, हिंदी आणि मराठीमध्ये उपलब्ध.",
      footerCredit: "प्रकल्प निर्माते: आर्य कैथल आणि यश तेलगवे • होस्टर: आर्य कैथल",
      footerHome: "मुख्यपृष्ठ",
      footerOctants: "अष्टांश",
      ctrlVecTitle: "स्थान सदिश P(x, y, z)",
      ctrlDistTitle: "बिंदू A व B + गुणोत्तर m:n",
      ctrlPlaneTitle: "प्रतल समीकरण: Ax + By + Cz = D",
      ctrlSphereTitle: "गोलाचे केंद्र C(h, k, l) व त्रिज्या r",
      lblX: "X निर्देशक",
      lblY: "Y निर्देशक",
      lblZ: "Z निर्देशक",
      lblCoeffA: "सहगुणक A",
      lblCoeffB: "सहगुणक B",
      lblCoeffC: "सहगुणक C",
      lblConstD: "स्थिरांक D",
      lblCenterH: "केंद्र h",
      lblCenterK: "केंद्र k",
      lblCenterL: "केंद्र l",
      lblRadius: "त्रिज्या r",
      lblRatioM: "गुणोत्तर m",
      lblRatioN: "गुणोत्तर n",
      roVectorOP: "सदिश OP",
      roMagnitude: "परिमाण |OP|",
      roDirCosines: "दिशा कोसाइन (l, m, n)",
      roRegion: "अष्टांश विभाग",
      roEuclidDist: "युक्लिडियन अंतर",
      roDirRatios: "दिशा गुणोत्तर",
      roSectionPt: "विभाजन बिंदू R",
      roNormalVec: 'लंब सदिश <span class="vec-sym">n</span>',
      roOriginDist: "आरंभबिंदूपासून अंतर",
      roIntercepts: "अक्ष छेदनबिंदू (x, y, z)",
      roSurfArea: "पृष्ठफळ (4πr²)",
      roVolume: "घनफळ (4/3 πr³)",
      roCartesian: "कार्टेशियन समीकरण",
      units: "एकक",
      sqUnits: "चौ. एकक",
      cuUnits: "घ. एकक",
      undef: "अपरिभाषित",
      onAxis: "अक्ष / निर्देशक प्रतलावर",
      qProgress: "प्रश्न {i} / {t}",
      qNext: "पुढील प्रश्न",
      qRestart: "क्विझ पुन्हा सुरू करा",
      qCorrect: "बरोबर उत्तर!",
      qWrong: "चूक उत्तर.",
      octantLabel: "अष्टांश",
      octantDescs: [
        "तीनही निर्देशक धन आहेत.",
        "ऋण X, धन Y आणि Z.",
        "ऋण X आणि Y, धन Z.",
        "धन X आणि Z, ऋण Y.",
        "धन X आणि Y, ऋण Z.",
        "ऋण X आणि Z, धन Y.",
        "तीनही निर्देशक ऋण आहेत.",
        "धन X, ऋण Y आणि Z.",
      ],
      quizItems: [
        {
          q: "बिंदू P(−4, 2, −5) कोणत्या अष्टांशात येतो?",
          options: ["अष्टांश II", "अष्टांश VI", "अष्टांश VII", "अष्टांश IV"],
          answer: 1,
          explain: "x < 0, y > 0 आणि z < 0 असल्याने चिन्हे (−, +, −) आहेत, म्हणजेच अष्टांश VI.",
        },
        {
          q: "O(0, 0, 0) पासून P(2, 3, 6) पर्यंतचे अंतर किती?",
          options: ["6 एकक", "7 एकक", "9 एकक", "11 एकक"],
          answer: 1,
          explain: "d = √(2² + 3² + 6²) = √(4 + 9 + 36) = √49 = 7 एकक.",
        },
        {
          q: "जर रेषेचे दिशा कोसाइन (l, m, n) असतील, तर l² + m² + n² चे मूल्य किती?",
          options: ["0", "1", "2", "3"],
          answer: 1,
          explain: "दिशा कोसाइन नेहमी l² + m² + n² = 1 या नियमाचे पालन करतात.",
        },
        {
          q: "3x − 4y + 5z = 12 या प्रतलाचा लंब सदिश कोणता?",
          options: ["⟨3, −4, 5⟩", "⟨3, 4, 12⟩", "⟨−4, 5, 12⟩", "⟨1, 1, 1⟩"],
          answer: 0,
          explain: "Ax + By + Cz = D साठी लंब सदिश ⟨A, B, C⟩ = ⟨3, −4, 5⟩ असतो.",
        },
      ],
    },
  };

  function t(key) {
    return TRANSLATIONS[currentLang][key] ?? TRANSLATIONS.en[key] ?? key;
  }

  // =========================================================================
  // 1. 3D MATH & PROJECTION UTILITIES
  // =========================================================================

  function rotatePoint(p, yaw, pitch) {
    // Rotate around Y (yaw) then X (pitch)
    const cosY = Math.cos(yaw);
    const sinY = Math.sin(yaw);
    const x1 = p.x * cosY - p.z * sinY;
    const z1 = p.x * sinY + p.z * cosY;

    const cosP = Math.cos(pitch);
    const sinP = Math.sin(pitch);
    const y2 = p.y * cosP - z1 * sinP;
    const z2 = p.y * sinP + z1 * cosP;

    return { x: x1, y: y2, z: z2 };
  }

  function projectPoint(p, cam, cx, cy, scale) {
    const r = rotatePoint(p, cam.yaw, cam.pitch);
    const fov = cam.fov || 14;
    const dist = fov + r.z;
    const factor = (fov / Math.max(2.2, dist)) * scale;
    return {
      x: cx + r.x * factor,
      y: cy - r.y * factor,
      z: r.z,
      scale: factor,
    };
  }

  function sizeCanvasToDisplay(canvas) {
    const dpr = Math.min(window.devicePixelRatio || 1, 2);
    const rect = canvas.getBoundingClientRect();
    const w = Math.max(1, Math.round(rect.width * dpr));
    const h = Math.max(1, Math.round(rect.height * dpr));
    if (canvas.width !== w || canvas.height !== h) {
      canvas.width = w;
      canvas.height = h;
    }
    return { width: rect.width, height: rect.height, dpr };
  }

  function drawArrowHead(ctx, from, to, color, size = 8) {
    const angle = Math.atan2(to.y - from.y, to.x - from.x);
    ctx.save();
    ctx.fillStyle = color;
    ctx.beginPath();
    ctx.moveTo(to.x, to.y);
    ctx.lineTo(to.x - size * Math.cos(angle - Math.PI / 6), to.y - size * Math.sin(angle - Math.PI / 6));
    ctx.lineTo(to.x - size * Math.cos(angle + Math.PI / 6), to.y - size * Math.sin(angle + Math.PI / 6));
    ctx.closePath();
    ctx.fill();
    ctx.restore();
  }

  function drawLine3D(ctx, cam, cx, cy, scale, a, b, color, width = 1.5, dashed = false) {
    const pa = projectPoint(a, cam, cx, cy, scale);
    const pb = projectPoint(b, cam, cx, cy, scale);
    ctx.save();
    ctx.strokeStyle = color;
    ctx.lineWidth = width;
    ctx.lineCap = "round";
    if (dashed) ctx.setLineDash([4, 4]);
    ctx.beginPath();
    ctx.moveTo(pa.x, pa.y);
    ctx.lineTo(pb.x, pb.y);
    ctx.stroke();
    ctx.restore();
    return { pa, pb };
  }

  function drawGlowDot(ctx, pt, radius, coreColor, glowColor) {
    ctx.save();
    const g = ctx.createRadialGradient(pt.x, pt.y, 1, pt.x, pt.y, radius * 2.4);
    g.addColorStop(0, coreColor);
    g.addColorStop(0.45, glowColor);
    g.addColorStop(1, "rgba(63, 210, 164, 0)");
    ctx.fillStyle = g;
    ctx.beginPath();
    ctx.arc(pt.x, pt.y, radius * 2.4, 0, Math.PI * 2);
    ctx.fill();

    ctx.fillStyle = coreColor;
    ctx.beginPath();
    ctx.arc(pt.x, pt.y, radius, 0, Math.PI * 2);
    ctx.fill();

    ctx.fillStyle = "rgba(255,255,255,0.85)";
    ctx.beginPath();
    ctx.arc(pt.x - radius * 0.28, pt.y - radius * 0.28, radius * 0.32, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }

  function drawAxes(ctx, cam, cx, cy, scale, extent = 5, labelSize = 11) {
    // Subtle ground XZ grid
    for (let i = -extent; i <= extent; i++) {
      if (i === 0) continue;
      const alpha = i % 2 === 0 ? 0.14 : 0.07;
      drawLine3D(ctx, cam, cx, cy, scale, { x: i, y: 0, z: -extent }, { x: i, y: 0, z: extent }, `rgba(40, 121, 192, ${alpha})`, 1);
      drawLine3D(ctx, cam, cx, cy, scale, { x: -extent, y: 0, z: i }, { x: extent, y: 0, z: i }, `rgba(40, 121, 192, ${alpha})`, 1);
    }

    const axes = [
      { neg: { x: -extent, y: 0, z: 0 }, pos: { x: extent, y: 0, z: 0 }, color: "#e11d48", label: "+X" },
      { neg: { x: 0, y: -extent, z: 0 }, pos: { x: 0, y: extent, z: 0 }, color: "#059669", label: "+Y" },
      { neg: { x: 0, y: 0, z: -extent }, pos: { x: 0, y: 0, z: extent }, color: "#2879c0", label: "+Z" },
    ];

    axes.forEach((ax) => {
      drawLine3D(ctx, cam, cx, cy, scale, ax.neg, { x: 0, y: 0, z: 0 }, "rgba(100, 116, 139, 0.28)", 1.2, true);
      const { pa, pb } = drawLine3D(ctx, cam, cx, cy, scale, { x: 0, y: 0, z: 0 }, ax.pos, ax.color, 2.1);
      drawArrowHead(ctx, pa, pb, ax.color, 7);

      const labelPt = projectPoint({ x: ax.pos.x * 1.12, y: ax.pos.y * 1.12, z: ax.pos.z * 1.12 }, cam, cx, cy, scale);
      ctx.save();
      ctx.font = `700 ${labelSize}px "JetBrains Mono", monospace`;
      ctx.fillStyle = ax.color;
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.fillText(ax.label, labelPt.x, labelPt.y);
      ctx.restore();
    });
  }

  function attachOrbitControls(canvas, camState, onInteract) {
    let dragging = false;
    let lastX = 0;
    let lastY = 0;

    canvas.addEventListener("pointerdown", (e) => {
      dragging = true;
      lastX = e.clientX;
      lastY = e.clientY;
      canvas.setPointerCapture(e.pointerId);
      if (onInteract) onInteract(true);
    });

    canvas.addEventListener("pointermove", (e) => {
      if (!dragging) return;
      const dx = e.clientX - lastX;
      const dy = e.clientY - lastY;
      lastX = e.clientX;
      lastY = e.clientY;
      camState.yaw += dx * 0.0085;
      camState.pitch = Math.max(-1.25, Math.min(1.25, camState.pitch + dy * 0.0085));
    });

    const endDrag = () => {
      dragging = false;
      if (onInteract) onInteract(false);
    };
    canvas.addEventListener("pointerup", endDrag);
    canvas.addEventListener("pointercancel", endDrag);

    canvas.addEventListener(
      "wheel",
      (e) => {
        if (!camState.allowZoom) return;
        e.preventDefault();
        camState.zoom = Math.max(0.6, Math.min(1.75, camState.zoom - e.deltaY * 0.0008));
      },
      { passive: false }
    );
  }

  // =========================================================================
  // 2. HERO CAPSULE 3D COORDINATE VISUALIZER
  // =========================================================================

  const heroCanvas = document.getElementById("hero3dCanvas");
  const heroCam = { yaw: 0.65, pitch: 0.42, fov: 15, zoom: 1, allowZoom: false };
  let heroDragging = false;

  if (heroCanvas) {
    attachOrbitControls(heroCanvas, heroCam, (isDown) => {
      heroDragging = isDown;
    });
  }

  function renderHeroCapsule(time) {
    if (!heroCanvas) return;
    const { width, height, dpr } = sizeCanvasToDisplay(heroCanvas);
    const ctx = heroCanvas.getContext("2d");
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    ctx.clearRect(0, 0, width, height);

    if (!heroDragging) {
      heroCam.yaw += 0.0045;
    }

    const cx = width / 2;
    const cy = height * 0.49;
    const scale = Math.min(width, height) * 0.078;

    drawAxes(ctx, heroCam, cx, cy, scale, 4.4, 11);

    // Highlighted point P(3, 4, 2) with floating crystal plane & projection box
    const P = { x: 3, y: 4, z: 2 };
    const pProj = projectPoint(P, heroCam, cx, cy, scale);
    const originProj = projectPoint({ x: 0, y: 0, z: 0 }, heroCam, cx, cy, scale);

    // Translucent emerald octant plane slice
    const slicePts = [
      { x: 0, y: 0, z: 0 },
      { x: P.x, y: 0, z: 0 },
      { x: P.x, y: P.y, z: P.z },
      { x: 0, y: P.y, z: P.z },
    ].map((pt) => projectPoint(pt, heroCam, cx, cy, scale));

    ctx.save();
    const grad = ctx.createLinearGradient(slicePts[0].x, slicePts[0].y, slicePts[2].x, slicePts[2].y);
    grad.addColorStop(0, "rgba(63, 210, 164, 0.24)");
    grad.addColorStop(1, "rgba(69, 167, 198, 0.34)");
    ctx.fillStyle = grad;
    ctx.strokeStyle = "rgba(43, 182, 138, 0.5)";
    ctx.lineWidth = 1.2;
    ctx.beginPath();
    slicePts.forEach((pt, idx) => (idx === 0 ? ctx.moveTo(pt.x, pt.y) : ctx.lineTo(pt.x, pt.y)));
    ctx.closePath();
    ctx.fill();
    ctx.stroke();
    ctx.restore();

    // Orthogonal projection dashed lines
    drawLine3D(ctx, heroCam, cx, cy, scale, P, { x: P.x, y: 0, z: P.z }, "rgba(40, 121, 192, 0.45)", 1.3, true);
    drawLine3D(ctx, heroCam, cx, cy, scale, { x: P.x, y: 0, z: P.z }, { x: P.x, y: 0, z: 0 }, "rgba(40, 121, 192, 0.3)", 1.2, true);
    drawLine3D(ctx, heroCam, cx, cy, scale, { x: P.x, y: 0, z: P.z }, { x: 0, y: 0, z: P.z }, "rgba(40, 121, 192, 0.3)", 1.2, true);

    // Vector arrow OP
    drawLine3D(ctx, heroCam, cx, cy, scale, { x: 0, y: 0, z: 0 }, P, "#1d8c7f", 2.8);
    drawArrowHead(ctx, originProj, pProj, "#1d8c7f", 9);

    // Orbiting translucent sphere around P
    const pulse = 8.5 + Math.sin(time * 0.003) * 1.4;
    drawGlowDot(ctx, pProj, pulse, "#2bb68a", "rgba(63, 210, 164, 0.48)");

    ctx.save();
    ctx.font = '700 11px "JetBrains Mono", monospace';
    ctx.fillStyle = "#1a232e";
    ctx.fillText("P(3, 4, 2)", pProj.x + 12, pProj.y - 8);
    ctx.restore();
  }

  // =========================================================================
  // 3. GLOSSY 3D GLASSMORPHIC MINI ILLUSTRATIONS (Featured + 3 Bottom Cards)
  // =========================================================================

  const miniCanvases = Array.from(document.querySelectorAll(".mini-3d-canvas"));

  function renderMiniIllustrations(time) {
    const t = time * 0.0011;
    miniCanvases.forEach((canvas) => {
      const shape = canvas.dataset.shape;
      const { width, height, dpr } = sizeCanvasToDisplay(canvas);
      const ctx = canvas.getContext("2d");
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      ctx.clearRect(0, 0, width, height);

      const cx = width / 2;
      const cy = height / 2;
      const scale = Math.min(width, height) * 0.14;
      const cam = { yaw: 0.55 + Math.sin(t * 0.7) * 0.25, pitch: 0.38, fov: 13 };

      if (shape === "vector-plane") {
        // Glossy emerald-mint 3D tetrahedron + intersecting glass plane
        const verts = [
          { x: 0, y: 2.3, z: 0 },
          { x: -2.0, y: -1.4, z: 1.5 },
          { x: 2.1, y: -1.2, z: 1.2 },
          { x: 0.1, y: -1.3, z: -2.1 },
        ];
        const faces = [
          [0, 1, 2],
          [0, 2, 3],
          [0, 3, 1],
          [1, 3, 2],
        ];
        const projected = verts.map((v) => projectPoint(v, cam, cx, cy, scale));
        faces.sort((fa, fb) => {
          const za = (projected[fa[0]].z + projected[fa[1]].z + projected[fa[2]].z) / 3;
          const zb = (projected[fb[0]].z + projected[fb[1]].z + projected[fb[2]].z) / 3;
          return zb - za;
        });

        faces.forEach((f, idx) => {
          const pts = f.map((i) => projected[i]);
          const g = ctx.createLinearGradient(pts[0].x, pts[0].y, pts[2].x, pts[2].y);
          g.addColorStop(0, idx % 2 === 0 ? "rgba(63, 210, 164, 0.76)" : "rgba(43, 182, 138, 0.62)");
          g.addColorStop(1, "rgba(69, 167, 198, 0.78)");
          ctx.fillStyle = g;
          ctx.strokeStyle = "rgba(255, 255, 255, 0.75)";
          ctx.lineWidth = 1.4;
          ctx.beginPath();
          ctx.moveTo(pts[0].x, pts[0].y);
          ctx.lineTo(pts[1].x, pts[1].y);
          ctx.lineTo(pts[2].x, pts[2].y);
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
        });

        // Glowing normal vector through apex
        const o = projectPoint({ x: 0, y: -0.4, z: 0 }, cam, cx, cy, scale);
        const tip = projectPoint({ x: 0, y: 3.1, z: 0 }, cam, cx, cy, scale);
        drawLine3D(ctx, cam, cx, cy, scale, { x: 0, y: -0.4, z: 0 }, { x: 0, y: 3.1, z: 0 }, "#0f766e", 2.6);
        drawArrowHead(ctx, o, tip, "#0f766e", 8);
        drawGlowDot(ctx, projected[0], 6, "#5ce66e", "rgba(92, 230, 110, 0.5)");
      } else if (shape === "distance-line") {
        // Wireframe bounding prism + 2 glossy spheres A and B
        const A = { x: -1.7, y: -1.2, z: -1.1 };
        const B = { x: 1.7, y: 1.3, z: 1.2 };
        const corners = [
          { x: A.x, y: A.y, z: A.z },
          { x: B.x, y: A.y, z: A.z },
          { x: B.x, y: A.y, z: B.z },
          { x: A.x, y: A.y, z: B.z },
          { x: A.x, y: B.y, z: A.z },
          { x: B.x, y: B.y, z: A.z },
          { x: B.x, y: B.y, z: B.z },
          { x: A.x, y: B.y, z: B.z },
        ];
        const edges = [
          [0, 1], [1, 2], [2, 3], [3, 0],
          [4, 5], [5, 6], [6, 7], [7, 4],
          [0, 4], [1, 5], [2, 6], [3, 7],
        ];
        edges.forEach(([i, j]) =>
          drawLine3D(ctx, cam, cx, cy, scale, corners[i], corners[j], "rgba(69, 167, 198, 0.42)", 1.3, true)
        );
        drawLine3D(ctx, cam, cx, cy, scale, A, B, "#1e8c93", 3);
        drawGlowDot(ctx, projectPoint(A, cam, cx, cy, scale), 9, "#3fd2a4", "rgba(63, 210, 164, 0.45)");
        drawGlowDot(ctx, projectPoint(B, cam, cx, cy, scale), 9, "#45a7c6", "rgba(69, 167, 198, 0.45)");
        drawGlowDot(ctx, projectPoint({ x: 0, y: 0.05, z: 0.05 }, cam, cx, cy, scale), 5, "#ffffff", "rgba(43, 182, 138, 0.5)");
      } else if (shape === "sphere-octant") {
        // Translucent emerald glass sphere with latitude/longitude ribs
        const r = 2.05;
        const centerProj = projectPoint({ x: 0, y: 0, z: 0 }, cam, cx, cy, scale);
        const radPx = r * scale;
        const sg = ctx.createRadialGradient(centerProj.x - radPx * 0.3, centerProj.y - radPx * 0.3, radPx * 0.12, centerProj.x, centerProj.y, radPx);
        sg.addColorStop(0, "rgba(180, 250, 228, 0.92)");
        sg.addColorStop(0.55, "rgba(63, 210, 164, 0.72)");
        sg.addColorStop(1, "rgba(30, 140, 147, 0.85)");
        ctx.fillStyle = sg;
        ctx.beginPath();
        ctx.arc(centerProj.x, centerProj.y, radPx, 0, Math.PI * 2);
        ctx.fill();

        // Longitude & latitude glass rings
        for (let ring = 0; ring < 3; ring++) {
          ctx.beginPath();
          for (let a = 0; a <= 36; a++) {
            const ang = (a / 36) * Math.PI * 2;
            const pt =
              ring === 0
                ? { x: Math.cos(ang) * r, y: 0, z: Math.sin(ang) * r }
                : ring === 1
                ? { x: Math.cos(ang) * r, y: Math.sin(ang) * r, z: 0 }
                : { x: 0, y: Math.cos(ang) * r, z: Math.sin(ang) * r };
            const pr = projectPoint(pt, cam, cx, cy, scale);
            if (a === 0) ctx.moveTo(pr.x, pr.y);
            else ctx.lineTo(pr.x, pr.y);
          }
          ctx.strokeStyle = "rgba(255, 255, 255, 0.55)";
          ctx.lineWidth = 1.25;
          ctx.stroke();
        }
      } else if (shape === "intersect-planes") {
        // Two intersecting translucent emerald/cyan glass planes (on steel card)
        const p1 = [
          { x: -2.1, y: -1.4, z: -1.2 },
          { x: 2.1, y: -1.4, z: 1.2 },
          { x: 2.1, y: 1.6, z: 1.2 },
          { x: -2.1, y: 1.6, z: -1.2 },
        ].map((v) => projectPoint(v, cam, cx, cy, scale));

        const p2 = [
          { x: -1.4, y: -1.5, z: 1.8 },
          { x: 1.4, y: -1.5, z: -1.8 },
          { x: 1.4, y: 1.5, z: -1.8 },
          { x: -1.4, y: 1.5, z: 1.8 },
        ].map((v) => projectPoint(v, cam, cx, cy, scale));

        [p1, p2].forEach((poly, idx) => {
          ctx.save();
          ctx.fillStyle = idx === 0 ? "rgba(110, 231, 183, 0.58)" : "rgba(125, 211, 252, 0.54)";
          ctx.strokeStyle = "rgba(255, 255, 255, 0.85)";
          ctx.lineWidth = 1.4;
          ctx.beginPath();
          poly.forEach((pt, i) => (i === 0 ? ctx.moveTo(pt.x, pt.y) : ctx.lineTo(pt.x, pt.y)));
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
          ctx.restore();
        });

        drawLine3D(ctx, cam, cx, cy, scale, { x: 0, y: -1.7, z: 0 }, { x: 0, y: 1.7, z: 0 }, "#ffffff", 2.4);
      }
    });
  }

  // =========================================================================
  // 4. INTERACTIVE OCTANTS EXPLORER
  // =========================================================================

  const OCTANTS = [
    { id: 1, name: "Octant I", signs: "(+, +, +)", sample: { x: 3, y: 3, z: 2 }, desc: "All three coordinates positive." },
    { id: 2, name: "Octant II", signs: "(-, +, +)", sample: { x: -3, y: 3, z: 2 }, desc: "Negative X, positive Y and Z." },
    { id: 3, name: "Octant III", signs: "(-, -, +)", sample: { x: -3, y: -2, z: 3 }, desc: "Negative X & Y, positive Z." },
    { id: 4, name: "Octant IV", signs: "(+, -, +)", sample: { x: 3, y: -2, z: 3 }, desc: "Positive X & Z, negative Y." },
    { id: 5, name: "Octant V", signs: "(+, +, -)", sample: { x: 3, y: 3, z: -2 }, desc: "Positive X & Y, negative Z." },
    { id: 6, name: "Octant VI", signs: "(-, +, -)", sample: { x: -3, y: 3, z: -2 }, desc: "Negative X & Z, positive Y." },
    { id: 7, name: "Octant VII", signs: "(-, -, -)", sample: { x: -3, y: -3, z: -2 }, desc: "All three coordinates negative." },
    { id: 8, name: "Octant VIII", signs: "(+, -, -)", sample: { x: 3, y: -3, z: -2 }, desc: "Positive X, negative Y and Z." },
  ];

  const octantGrid = document.getElementById("octantGrid");
  let activeOctantId = 1;

  function classifyOctant(x, y, z) {
    if (x === 0 || y === 0 || z === 0) return t("onAxis");
    const found = OCTANTS.find(
      (o) =>
        (x > 0 ? o.sample.x > 0 : o.sample.x < 0) &&
        (y > 0 ? o.sample.y > 0 : o.sample.y < 0) &&
        (z > 0 ? o.sample.z > 0 : o.sample.z < 0)
    );
    return found ? `${t("octantLabel")} ${romanNum(found.id)} ${found.signs}` : "Origin";
  }

  function romanNum(n) {
    return ["I", "II", "III", "IV", "V", "VI", "VII", "VIII"][n - 1] || String(n);
  }

  function renderOctants() {
    if (!octantGrid) return;
    const descs = t("octantDescs");
    octantGrid.innerHTML = OCTANTS.map(
      (o, idx) => `
      <button type="button" class="octant-card ${o.id === activeOctantId ? "is-active" : ""}" data-octant="${o.id}">
        <div class="octant-card-head">
          <span class="octant-num">${t("octantLabel")} ${romanNum(o.id)}</span>
          <span class="octant-signs">${o.signs}</span>
        </div>
        <div class="octant-example">P(${o.sample.x}, ${o.sample.y}, ${o.sample.z})</div>
        <div class="octant-desc">${descs[idx] || o.desc}</div>
      </button>
    `
    ).join("");

    octantGrid.querySelectorAll(".octant-card").forEach((btn) => {
      btn.addEventListener("click", () => {
        activeOctantId = Number(btn.dataset.octant);
        const oct = OCTANTS.find((o) => o.id === activeOctantId);
        if (oct) {
          labState.vec = { ...oct.sample };
          setLabMode("vectors");
          renderOctants();
          document.getElementById("lab").scrollIntoView({ behavior: "smooth" });
        }
      });
    });
  }

  // =========================================================================
  // 5. INTERACTIVE 3D COORDINATE LAB
  // =========================================================================

  const labCanvas = document.getElementById("lab3dCanvas");
  const labControlsBody = document.getElementById("labControlsBody");
  const labReadouts = document.getElementById("labReadouts");
  const resetViewBtn = document.getElementById("resetViewBtn");
  const toggleSpinBtn = document.getElementById("toggleSpinBtn");
  const zoomInBtn = document.getElementById("zoomInBtn");
  const zoomOutBtn = document.getElementById("zoomOutBtn");

  const labCam = { yaw: 0.72, pitch: 0.42, fov: 16, zoom: 1, allowZoom: true };
  let labAutoSpin = true;
  let labDragging = false;

  const labState = {
    mode: "vectors",
    vec: { x: 3, y: 4, z: 2 },
    distA: { x: -2, y: 1, z: -2 },
    distB: { x: 3, y: 3, z: 2 },
    ratioM: 1,
    ratioN: 1,
    plane: { a: 2, b: 3, c: 2, d: 6 },
    sphere: { h: 0.5, k: 0.5, l: 0, r: 2.5 },
  };

  if (labCanvas) {
    attachOrbitControls(labCanvas, labCam, (isDown) => {
      labDragging = isDown;
    });
  }

  if (resetViewBtn) {
    resetViewBtn.addEventListener("click", () => {
      labCam.yaw = 0.72;
      labCam.pitch = 0.42;
      labCam.zoom = 1;
    });
  }

  if (zoomInBtn) {
    zoomInBtn.addEventListener("click", () => {
      labCam.zoom = Math.min(1.75, labCam.zoom + 0.15);
    });
  }

  if (zoomOutBtn) {
    zoomOutBtn.addEventListener("click", () => {
      labCam.zoom = Math.max(0.6, labCam.zoom - 0.15);
    });
  }

  if (toggleSpinBtn) {
    toggleSpinBtn.addEventListener("click", () => {
      labAutoSpin = !labAutoSpin;
      toggleSpinBtn.textContent = labAutoSpin ? t("autoRotateOn") : t("autoRotateOff");
    });
  }

  function sliderHTML(id, label, min, max, step, val) {
    return `
      <div class="slider-row">
        <label for="${id}">${label}</label>
        <input id="${id}" type="range" min="${min}" max="${max}" step="${step}" value="${val}" />
        <span class="slider-val" id="${id}-val">${val}</span>
      </div>
    `;
  }

  function bindSlider(id, getter, setter) {
    const el = document.getElementById(id);
    const valEl = document.getElementById(`${id}-val`);
    if (!el) return;
    el.addEventListener("input", () => {
      const v = Number(el.value);
      setter(v);
      if (valEl) valEl.textContent = String(v);
      updateLabReadouts();
    });
    if (valEl) valEl.textContent = String(getter());
  }

  function renderLabControls() {
    if (!labControlsBody) return;

    if (labState.mode === "vectors") {
      labControlsBody.innerHTML = `
        <h3 class="control-group-title">${t("ctrlVecTitle")}</h3>
        <div class="slider-grid">
          ${sliderHTML("vx", t("lblX"), -5, 5, 0.5, labState.vec.x)}
          ${sliderHTML("vy", t("lblY"), -5, 5, 0.5, labState.vec.y)}
          ${sliderHTML("vz", t("lblZ"), -5, 5, 0.5, labState.vec.z)}
        </div>
      `;
      bindSlider("vx", () => labState.vec.x, (v) => (labState.vec.x = v));
      bindSlider("vy", () => labState.vec.y, (v) => (labState.vec.y = v));
      bindSlider("vz", () => labState.vec.z, (v) => (labState.vec.z = v));
    } else if (labState.mode === "distance") {
      labControlsBody.innerHTML = `
        <h3 class="control-group-title">${t("ctrlDistTitle")}</h3>
        <div class="slider-grid">
          ${sliderHTML("ax", "A.x", -4, 4, 0.5, labState.distA.x)}
          ${sliderHTML("ay", "A.y", -4, 4, 0.5, labState.distA.y)}
          ${sliderHTML("az", "A.z", -4, 4, 0.5, labState.distA.z)}
          ${sliderHTML("bx", "B.x", -4, 4, 0.5, labState.distB.x)}
          ${sliderHTML("by", "B.y", -4, 4, 0.5, labState.distB.y)}
          ${sliderHTML("bz", "B.z", -4, 4, 0.5, labState.distB.z)}
          ${sliderHTML("rm", t("lblRatioM"), 1, 5, 1, labState.ratioM)}
          ${sliderHTML("rn", t("lblRatioN"), 1, 5, 1, labState.ratioN)}
        </div>
      `;
      bindSlider("ax", () => labState.distA.x, (v) => (labState.distA.x = v));
      bindSlider("ay", () => labState.distA.y, (v) => (labState.distA.y = v));
      bindSlider("az", () => labState.distA.z, (v) => (labState.distA.z = v));
      bindSlider("bx", () => labState.distB.x, (v) => (labState.distB.x = v));
      bindSlider("by", () => labState.distB.y, (v) => (labState.distB.y = v));
      bindSlider("bz", () => labState.distB.z, (v) => (labState.distB.z = v));
      bindSlider("rm", () => labState.ratioM, (v) => (labState.ratioM = v));
      bindSlider("rn", () => labState.ratioN, (v) => (labState.ratioN = v));
    } else if (labState.mode === "planes") {
      labControlsBody.innerHTML = `
        <h3 class="control-group-title">${t("ctrlPlaneTitle")}</h3>
        <div class="slider-grid">
          ${sliderHTML("pa", t("lblCoeffA"), -4, 4, 0.5, labState.plane.a)}
          ${sliderHTML("pb", t("lblCoeffB"), -4, 4, 0.5, labState.plane.b)}
          ${sliderHTML("pc", t("lblCoeffC"), -4, 4, 0.5, labState.plane.c)}
          ${sliderHTML("pd", t("lblConstD"), -8, 8, 0.5, labState.plane.d)}
        </div>
      `;
      bindSlider("pa", () => labState.plane.a, (v) => (labState.plane.a = v));
      bindSlider("pb", () => labState.plane.b, (v) => (labState.plane.b = v));
      bindSlider("pc", () => labState.plane.c, (v) => (labState.plane.c = v));
      bindSlider("pd", () => labState.plane.d, (v) => (labState.plane.d = v));
    } else if (labState.mode === "sphere") {
      labControlsBody.innerHTML = `
        <h3 class="control-group-title">${t("ctrlSphereTitle")}</h3>
        <div class="slider-grid">
          ${sliderHTML("sh", t("lblCenterH"), -2.5, 2.5, 0.5, labState.sphere.h)}
          ${sliderHTML("sk", t("lblCenterK"), -2.5, 2.5, 0.5, labState.sphere.k)}
          ${sliderHTML("sl", t("lblCenterL"), -2.5, 2.5, 0.5, labState.sphere.l)}
          ${sliderHTML("sr", t("lblRadius"), 1, 3.8, 0.2, labState.sphere.r)}
        </div>
      `;
      bindSlider("sh", () => labState.sphere.h, (v) => (labState.sphere.h = v));
      bindSlider("sk", () => labState.sphere.k, (v) => (labState.sphere.k = v));
      bindSlider("sl", () => labState.sphere.l, (v) => (labState.sphere.l = v));
      bindSlider("sr", () => labState.sphere.r, (v) => (labState.sphere.r = v));
    }

    updateLabReadouts();
  }

  function readoutCard(label, val, full = false) {
    return `
      <div class="readout-box ${full ? "full" : ""}">
        <span class="readout-label">${label}</span>
        <span class="readout-value">${val}</span>
      </div>
    `;
  }

  function updateLabReadouts() {
    if (!labReadouts) return;

    if (labState.mode === "vectors") {
      const { x, y, z } = labState.vec;
      const mag = Math.hypot(x, y, z);
      const l = mag > 0 ? (x / mag).toFixed(3) : "0.000";
      const m = mag > 0 ? (y / mag).toFixed(3) : "0.000";
      const n = mag > 0 ? (z / mag).toFixed(3) : "0.000";
      labReadouts.innerHTML =
        readoutCard(t("roVectorOP"), `${x}<span class="vec-hat">i</span> + ${y}<span class="vec-hat">j</span> + ${z}<span class="vec-hat">k</span>`) +
        readoutCard(t("roMagnitude"), `${mag.toFixed(3)} ${t("units")}`) +
        readoutCard(t("roDirCosines"), `(${l}, ${m}, ${n})`, true) +
        readoutCard(t("roRegion"), classifyOctant(x, y, z), true);
    } else if (labState.mode === "distance") {
      const { distA: A, distB: B, ratioM: m, ratioN: n } = labState;
      const dx = B.x - A.x;
      const dy = B.y - A.y;
      const dz = B.z - A.z;
      const d = Math.hypot(dx, dy, dz);
      const rx = ((m * B.x + n * A.x) / (m + n)).toFixed(2);
      const ry = ((m * B.y + n * A.y) / (m + n)).toFixed(2);
      const rz = ((m * B.z + n * A.z) / (m + n)).toFixed(2);
      labReadouts.innerHTML =
        readoutCard(t("roEuclidDist"), `${d.toFixed(3)} ${t("units")}`) +
        readoutCard(t("roDirRatios"), `⟨${dx}, ${dy}, ${dz}⟩`) +
        readoutCard(`${t("roSectionPt")} (${m}:${n})`, `(${rx}, ${ry}, ${rz})`, true);
    } else if (labState.mode === "planes") {
      const { a, b, c, d } = labState.plane;
      const nMag = Math.hypot(a, b, c);
      const distOrigin = nMag > 0 ? (Math.abs(d) / nMag).toFixed(3) : t("undef");
      const ix = a !== 0 ? (d / a).toFixed(2) : "∞";
      const iy = b !== 0 ? (d / b).toFixed(2) : "∞";
      const iz = c !== 0 ? (d / c).toFixed(2) : "∞";
      labReadouts.innerHTML =
        readoutCard(t("roNormalVec"), `⟨${a}, ${b}, ${c}⟩`) +
        readoutCard(t("roOriginDist"), `${distOrigin}`) +
        readoutCard(t("roIntercepts"), `(${ix}, ${iy}, ${iz})`, true);
    } else if (labState.mode === "sphere") {
      const { h, k, l, r } = labState.sphere;
      const area = 4 * Math.PI * r * r;
      const vol = (4 / 3) * Math.PI * r * r * r;
      labReadouts.innerHTML =
        readoutCard(t("roSurfArea"), `${area.toFixed(2)} ${t("sqUnits")}`) +
        readoutCard(t("roVolume"), `${vol.toFixed(2)} ${t("cuUnits")}`) +
        readoutCard(t("roCartesian"), `(x ${h >= 0 ? "-" : "+"} ${Math.abs(h)})² + (y ${k >= 0 ? "-" : "+"} ${Math.abs(k)})² + (z ${l >= 0 ? "-" : "+"} ${Math.abs(l)})² = ${(r * r).toFixed(2)}`, true);
    }
  }

  function clipPlaneToCube(a, b, c, d, bound = 4.5) {
    // Intersect plane ax + by + cz = d with all 12 edges of cube [-bound, bound]^3
    const corners = [
      [-bound, -bound, -bound],
      [bound, -bound, -bound],
      [bound, bound, -bound],
      [-bound, bound, -bound],
      [-bound, -bound, bound],
      [bound, -bound, bound],
      [bound, bound, bound],
      [-bound, bound, bound],
    ];
    const edges = [
      [0, 1], [1, 2], [2, 3], [3, 0],
      [4, 5], [5, 6], [6, 7], [7, 4],
      [0, 4], [1, 5], [2, 6], [3, 7],
    ];
    const pts = [];
    const evalP = (p) => a * p[0] + b * p[1] + c * p[2] - d;

    edges.forEach(([i, j]) => {
      const p1 = corners[i];
      const p2 = corners[j];
      const v1 = evalP(p1);
      const v2 = evalP(p2);
      if (Math.abs(v1 - v2) > 1e-6 && ((v1 <= 0 && v2 >= 0) || (v1 >= 0 && v2 <= 0))) {
        const t = v1 / (v1 - v2);
        pts.push({
          x: p1[0] + t * (p2[0] - p1[0]),
          y: p1[1] + t * (p2[1] - p1[1]),
          z: p1[2] + t * (p2[2] - p1[2]),
        });
      }
    });

    if (pts.length < 3) return [];
    const centroid = pts.reduce((acc, p) => ({ x: acc.x + p.x / pts.length, y: acc.y + p.y / pts.length, z: acc.z + p.z / pts.length }), { x: 0, y: 0, z: 0 });
    const nLen = Math.hypot(a, b, c) || 1;
    const nx = a / nLen;
    const ny = b / nLen;
    const nz = c / nLen;
    // Tangent basis for angular sorting
    const ref = Math.abs(nx) < 0.8 ? { x: 1, y: 0, z: 0 } : { x: 0, y: 1, z: 0 };
    const u = {
      x: ny * ref.z - nz * ref.y,
      y: nz * ref.x - nx * ref.z,
      z: nx * ref.y - ny * ref.x,
    };
    const uLen = Math.hypot(u.x, u.y, u.z) || 1;
    u.x /= uLen;
    u.y /= uLen;
    u.z /= uLen;
    const v = {
      x: ny * u.z - nz * u.y,
      y: nz * u.x - nx * u.z,
      z: nx * u.y - ny * u.x,
    };

    pts.sort((pA, pB) => {
      const da = { x: pA.x - centroid.x, y: pA.y - centroid.y, z: pA.z - centroid.z };
      const db = { x: pB.x - centroid.x, y: pB.y - centroid.y, z: pB.z - centroid.z };
      const angA = Math.atan2(da.x * v.x + da.y * v.y + da.z * v.z, da.x * u.x + da.y * u.y + da.z * u.z);
      const angB = Math.atan2(db.x * v.x + db.y * v.y + db.z * v.z, db.x * u.x + db.y * u.y + db.z * u.z);
      return angA - angB;
    });
    return pts;
  }

  function renderLabScene() {
    if (!labCanvas) return;
    const { width, height, dpr } = sizeCanvasToDisplay(labCanvas);
    const ctx = labCanvas.getContext("2d");
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    ctx.clearRect(0, 0, width, height);

    if (labAutoSpin && !labDragging) {
      labCam.yaw += 0.0035;
    }

    const cx = width / 2;
    const cy = height * 0.52;
    const scale = Math.min(width, height) * 0.08 * labCam.zoom;

    drawAxes(ctx, labCam, cx, cy, scale, 5, 12);

    if (labState.mode === "vectors") {
      const P = labState.vec;
      const originP = projectPoint({ x: 0, y: 0, z: 0 }, labCam, cx, cy, scale);
      const pProj = projectPoint(P, labCam, cx, cy, scale);

      // Dashed bounding box
      drawLine3D(ctx, labCam, cx, cy, scale, P, { x: P.x, y: 0, z: P.z }, "rgba(40, 121, 192, 0.48)", 1.3, true);
      drawLine3D(ctx, labCam, cx, cy, scale, { x: P.x, y: 0, z: P.z }, { x: P.x, y: 0, z: 0 }, "rgba(40, 121, 192, 0.35)", 1.2, true);
      drawLine3D(ctx, labCam, cx, cy, scale, { x: P.x, y: 0, z: P.z }, { x: 0, y: 0, z: P.z }, "rgba(40, 121, 192, 0.35)", 1.2, true);
      drawLine3D(ctx, labCam, cx, cy, scale, P, { x: 0, y: P.y, z: 0 }, "rgba(43, 182, 138, 0.3)", 1.2, true);

      drawLine3D(ctx, labCam, cx, cy, scale, { x: 0, y: 0, z: 0 }, P, "#1e8c93", 3.2);
      drawArrowHead(ctx, originP, pProj, "#1e8c93", 10);
      drawGlowDot(ctx, pProj, 7.5, "#2bb68a", "rgba(63, 210, 164, 0.5)");

      ctx.font = '700 12px "JetBrains Mono", monospace';
      ctx.fillStyle = "#1a232e";
      ctx.fillText(`P(${P.x}, ${P.y}, ${P.z})`, pProj.x + 11, pProj.y - 8);
    } else if (labState.mode === "distance") {
      const A = labState.distA;
      const B = labState.distB;
      const m = labState.ratioM;
      const n = labState.ratioN;
      const R = {
        x: (m * B.x + n * A.x) / (m + n),
        y: (m * B.y + n * A.y) / (m + n),
        z: (m * B.z + n * A.z) / (m + n),
      };

      drawLine3D(ctx, labCam, cx, cy, scale, A, { x: A.x, y: 0, z: A.z }, "rgba(100,116,139,0.3)", 1, true);
      drawLine3D(ctx, labCam, cx, cy, scale, B, { x: B.x, y: 0, z: B.z }, "rgba(100,116,139,0.3)", 1, true);
      drawLine3D(ctx, labCam, cx, cy, scale, A, B, "#2879c0", 3);

      const pA = projectPoint(A, labCam, cx, cy, scale);
      const pB = projectPoint(B, labCam, cx, cy, scale);
      const pR = projectPoint(R, labCam, cx, cy, scale);

      drawGlowDot(ctx, pA, 7, "#3fd2a4", "rgba(63, 210, 164, 0.45)");
      drawGlowDot(ctx, pB, 7, "#2879c0", "rgba(40, 121, 192, 0.45)");
      drawGlowDot(ctx, pR, 5.5, "#f59e0b", "rgba(245, 158, 11, 0.4)");

      ctx.font = '700 11px "JetBrains Mono", monospace';
      ctx.fillStyle = "#1a232e";
      ctx.fillText(`A(${A.x},${A.y},${A.z})`, pA.x + 10, pA.y - 6);
      ctx.fillText(`B(${B.x},${B.y},${B.z})`, pB.x + 10, pB.y - 6);
      ctx.fillStyle = "#b45309";
      ctx.fillText("R", pR.x + 9, pR.y + 12);
    } else if (labState.mode === "planes") {
      const { a, b, c, d } = labState.plane;
      if (Math.abs(a) + Math.abs(b) + Math.abs(c) > 0.01) {
        const poly = clipPlaneToCube(a, b, c, d, 4.2);
        if (poly.length >= 3) {
          const projPoly = poly.map((pt) => projectPoint(pt, labCam, cx, cy, scale));
          ctx.save();
          const pg = ctx.createLinearGradient(projPoly[0].x, projPoly[0].y, projPoly[2].x, projPoly[2].y);
          pg.addColorStop(0, "rgba(63, 210, 164, 0.42)");
          pg.addColorStop(1, "rgba(69, 167, 198, 0.48)");
          ctx.fillStyle = pg;
          ctx.strokeStyle = "rgba(30, 140, 147, 0.85)";
          ctx.lineWidth = 1.8;
          ctx.beginPath();
          projPoly.forEach((p, idx) => (idx === 0 ? ctx.moveTo(p.x, p.y) : ctx.lineTo(p.x, p.y)));
          ctx.closePath();
          ctx.fill();
          ctx.stroke();
          ctx.restore();
        }
        // Normal vector from origin
        const nLen = Math.hypot(a, b, c) || 1;
        const nTip = { x: (a / nLen) * 2.5, y: (b / nLen) * 2.5, z: (c / nLen) * 2.5 };
        const o = projectPoint({ x: 0, y: 0, z: 0 }, labCam, cx, cy, scale);
        const t = projectPoint(nTip, labCam, cx, cy, scale);
        drawLine3D(ctx, labCam, cx, cy, scale, { x: 0, y: 0, z: 0 }, nTip, "#0f766e", 2.8);
        drawArrowHead(ctx, o, t, "#0f766e", 8);
        ctx.font = '700 11px "JetBrains Mono", monospace';
        ctx.fillStyle = "#0f766e";
        ctx.fillText("n", t.x + 8, t.y - 4);
        // Draw crisp vector arrow above 'n' on canvas
        ctx.strokeStyle = "#0f766e";
        ctx.lineWidth = 1.3;
        ctx.beginPath();
        ctx.moveTo(t.x + 7, t.y - 14);
        ctx.lineTo(t.x + 16, t.y - 14);
        ctx.lineTo(t.x + 13.5, t.y - 16.5);
        ctx.stroke();
      }
    } else if (labState.mode === "sphere") {
      const { h, k, l, r } = labState.sphere;
      const center = { x: h, y: k, z: l };
      const cProj = projectPoint(center, labCam, cx, cy, scale);
      const radPx = r * cProj.scale;

      ctx.save();
      const sg = ctx.createRadialGradient(cProj.x - radPx * 0.28, cProj.y - radPx * 0.28, radPx * 0.08, cProj.x, cProj.y, radPx);
      sg.addColorStop(0, "rgba(186, 250, 232, 0.72)");
      sg.addColorStop(0.6, "rgba(63, 210, 164, 0.36)");
      sg.addColorStop(1, "rgba(40, 121, 192, 0.45)");
      ctx.fillStyle = sg;
      ctx.beginPath();
      ctx.arc(cProj.x, cProj.y, radPx, 0, Math.PI * 2);
      ctx.fill();
      ctx.strokeStyle = "rgba(30, 140, 147, 0.55)";
      ctx.lineWidth = 1.4;
      ctx.stroke();
      ctx.restore();

      // Wireframe rings around center
      for (let ring = 0; ring < 3; ring++) {
        ctx.beginPath();
        for (let i = 0; i <= 40; i++) {
          const ang = (i / 40) * Math.PI * 2;
          const pt =
            ring === 0
              ? { x: h + Math.cos(ang) * r, y: k, z: l + Math.sin(ang) * r }
              : ring === 1
              ? { x: h + Math.cos(ang) * r, y: k + Math.sin(ang) * r, z: l }
              : { x: h, y: k + Math.cos(ang) * r, z: l + Math.sin(ang) * r };
          const pr = projectPoint(pt, labCam, cx, cy, scale);
          if (i === 0) ctx.moveTo(pr.x, pr.y);
          else ctx.lineTo(pr.x, pr.y);
        }
        ctx.strokeStyle = "rgba(255, 255, 255, 0.7)";
        ctx.lineWidth = 1.15;
        ctx.stroke();
      }

      const rim = { x: h + r, y: k, z: l };
      drawLine3D(ctx, labCam, cx, cy, scale, center, rim, "#1a232e", 2);
      drawGlowDot(ctx, cProj, 5.5, "#1a232e", "rgba(40, 121, 192, 0.35)");
    }
  }

  function setLabMode(mode) {
    labState.mode = mode;
    document.querySelectorAll(".mode-tab").forEach((tab) => {
      const isMatch = tab.dataset.mode === mode;
      tab.classList.toggle("active", isMatch);
      tab.setAttribute("aria-selected", String(isMatch));
    });
    renderLabControls();
  }

  document.querySelectorAll(".mode-tab").forEach((tab) => {
    tab.addEventListener("click", () => setLabMode(tab.dataset.mode));
  });

  document.querySelectorAll("[data-mode]").forEach((el) => {
    if (!el.classList.contains("mode-tab")) {
      el.addEventListener("click", () => {
        setLabMode(el.dataset.mode);
      });
    }
  });

  // =========================================================================
  // 6. INTERACTIVE PRACTICE QUIZ
  // =========================================================================

  const QUIZ = [
    {
      q: "Which octant contains the point P(−4, 2, −5)?",
      options: ["Octant II", "Octant VI", "Octant VII", "Octant IV"],
      answer: 1,
      explain: "Since x < 0, y > 0, and z < 0, the signs are (−, +, −), which is Octant VI.",
    },
    {
      q: "What is the Euclidean distance from O(0, 0, 0) to P(2, 3, 6)?",
      options: ["6 units", "7 units", "9 units", "11 units"],
      answer: 1,
      explain: "d = √(2² + 3² + 6²) = √(4 + 9 + 36) = √49 = 7 units.",
    },
    {
      q: "If a line has direction cosines (l, m, n), what is the value of l² + m² + n²?",
      options: ["0", "1", "2", "3"],
      answer: 1,
      explain: "Direction cosines satisfy the fundamental unit-vector identity l² + m² + n² = 1.",
    },
    {
      q: "What is a normal vector to the plane 3x − 4y + 5z = 12?",
      options: ["⟨3, −4, 5⟩", "⟨3, 4, 12⟩", "⟨−4, 5, 12⟩", "⟨1, 1, 1⟩"],
      answer: 0,
      explain: "For Ax + By + Cz = D, the normal vector coefficients are directly ⟨A, B, C⟩ = ⟨3, −4, 5⟩.",
    },
  ];

  let quizIndex = 0;
  let quizScore = 0;
  let quizAnswered = 0;
  let currentLocked = false;

  const quizProgress = document.getElementById("quizProgress");
  const quizQuestion = document.getElementById("quizQuestion");
  const quizOptions = document.getElementById("quizOptions");
  const quizFeedback = document.getElementById("quizFeedback");
  const quizScoreEl = document.getElementById("quizScore");
  const nextQuestionBtn = document.getElementById("nextQuestionBtn");

  function renderQuizQuestion() {
    if (!quizQuestion) return;
    currentLocked = false;
    const quizList = t("quizItems");
    const item = quizList[quizIndex];
    quizProgress.textContent = t("qProgress").replace("{i}", quizIndex + 1).replace("{t}", quizList.length);
    quizQuestion.textContent = item.q;
    quizFeedback.textContent = "";
    nextQuestionBtn.disabled = true;
    nextQuestionBtn.textContent = quizIndex === quizList.length - 1 ? t("qRestart") : t("qNext");

    quizOptions.innerHTML = item.options
      .map((opt, idx) => `<button type="button" class="quiz-option" data-idx="${idx}">${opt}</button>`)
      .join("");

    quizOptions.querySelectorAll(".quiz-option").forEach((btn) => {
      btn.addEventListener("click", () => {
        if (currentLocked) return;
        currentLocked = true;
        quizAnswered++;
        const chosen = Number(btn.dataset.idx);
        const correct = item.answer;

        quizOptions.querySelectorAll(".quiz-option").forEach((optBtn, idx) => {
          optBtn.disabled = true;
          if (idx === correct) optBtn.classList.add("is-correct");
          if (idx === chosen && chosen !== correct) optBtn.classList.add("is-wrong");
        });

        if (chosen === correct) {
          quizScore++;
          quizFeedback.textContent = `${t("qCorrect")} ${item.explain}`;
        } else {
          quizFeedback.textContent = `${t("qWrong")} ${item.explain}`;
        }
        quizScoreEl.textContent = `${quizScore} / ${quizAnswered}`;
        nextQuestionBtn.disabled = false;
      });
    });
  }

  if (nextQuestionBtn) {
    nextQuestionBtn.addEventListener("click", () => {
      const quizList = t("quizItems");
      if (quizIndex === quizList.length - 1) {
        quizIndex = 0;
        quizScore = 0;
        quizAnswered = 0;
        quizScoreEl.textContent = "0 / 0";
      } else {
        quizIndex++;
      }
      renderQuizQuestion();
    });
  }

  // =========================================================================
  // 7. 5-STAR RATING SYSTEM
  // =========================================================================

  const starPicker = document.getElementById("starPicker");
  const submitRatingBtn = document.getElementById("submitRatingBtn");
  const ratingCommentInput = document.getElementById("ratingCommentInput");
  const ratingAvgNum = document.getElementById("ratingAvgNum");
  const ratingStaticStars = document.getElementById("ratingStaticStars");
  const ratingCountText = document.getElementById("ratingCountText");
  const ratingStatus = document.getElementById("ratingStatus");

  let selectedStars = 0;
  let ratingSum = 117;
  let ratingCount = 24;

  try {
    const saved = JSON.parse(localStorage.getItem("axis3d_rating_stats") || "null");
    if (saved && typeof saved.sum === "number" && typeof saved.count === "number") {
      ratingSum = saved.sum;
      ratingCount = saved.count;
    }
  } catch {
    // Ignore storage access errors
  }

  function refreshStarVisuals(hoverCount = 0) {
    if (!starPicker) return;
    const activeCount = hoverCount || selectedStars;
    starPicker.querySelectorAll(".star-btn").forEach((btn) => {
      const val = Number(btn.dataset.star);
      btn.classList.toggle("is-selected", val <= selectedStars);
      btn.classList.toggle("is-hovered", hoverCount > 0 && val <= activeCount);
    });
  }

  function updateRatingSummary() {
    const avg = Math.min(5, Math.max(1, ratingSum / ratingCount));
    if (ratingAvgNum) ratingAvgNum.textContent = avg.toFixed(1);
    if (ratingStaticStars) {
      const filled = Math.round(avg);
      ratingStaticStars.textContent = "★".repeat(filled) + "☆".repeat(5 - filled);
    }
    if (ratingCountText) ratingCountText.textContent = t("ratingCount").replace("{n}", String(ratingCount));
  }

  if (starPicker) {
    starPicker.querySelectorAll(".star-btn").forEach((btn) => {
      const val = Number(btn.dataset.star);
      btn.addEventListener("mouseenter", () => refreshStarVisuals(val));
      btn.addEventListener("mouseleave", () => refreshStarVisuals(0));
      btn.addEventListener("click", () => {
        selectedStars = val;
        refreshStarVisuals(0);
        if (ratingStatus) ratingStatus.textContent = "";
      });
    });
  }

  if (submitRatingBtn) {
    submitRatingBtn.addEventListener("click", () => {
      if (selectedStars < 1) {
        if (ratingStatus) ratingStatus.textContent = t("ratingNeedStar");
        return;
      }
      ratingSum += selectedStars;
      ratingCount += 1;
      try {
        localStorage.setItem("axis3d_rating_stats", JSON.stringify({ sum: ratingSum, count: ratingCount }));
      } catch {
        // Ignore storage errors
      }
      updateRatingSummary();
      if (ratingStatus) {
        const msg = t("ratingThanks").replace("{s}", String(selectedStars));
        const note = ratingCommentInput && ratingCommentInput.value.trim() ? ` (“${ratingCommentInput.value.trim()}”)` : "";
        ratingStatus.textContent = msg + note;
      }
      if (ratingCommentInput) ratingCommentInput.value = "";
    });
  }

  // =========================================================================
  // 8. LANGUAGE SWITCHER CONTROLLER
  // =========================================================================

  function applyLanguage(lang) {
    currentLang = TRANSLATIONS[lang] ? lang : "en";
    document.documentElement.lang = currentLang;

    document.querySelectorAll(".lang-tab").forEach((tab) => {
      const isActive = tab.dataset.lang === currentLang;
      tab.classList.toggle("active", isActive);
      tab.setAttribute("aria-selected", String(isActive));
    });

    document.querySelectorAll("[data-i18n]").forEach((el) => {
      el.textContent = t(el.dataset.i18n);
    });

    document.querySelectorAll("[data-i18n-html]").forEach((el) => {
      el.innerHTML = t(el.dataset.i18nHtml);
    });

    document.querySelectorAll("[data-i18n-placeholder]").forEach((el) => {
      el.placeholder = t(el.dataset.i18nPlaceholder);
    });

    if (toggleSpinBtn) {
      toggleSpinBtn.textContent = labAutoSpin ? t("autoRotateOn") : t("autoRotateOff");
    }

    renderOctants();
    renderLabControls();
    renderQuizQuestion();
    updateRatingSummary();
  }

  document.querySelectorAll(".lang-tab").forEach((tab) => {
    tab.addEventListener("click", () => {
      applyLanguage(tab.dataset.lang);
    });
  });

  // =========================================================================
  // 7. MOBILE NAVIGATION DRAWER
  // =========================================================================

  const mobileMenuBtn = document.getElementById("mobileMenuBtn");
  const mobileDrawer = document.getElementById("mobileDrawer");

  if (mobileMenuBtn && mobileDrawer) {
    mobileMenuBtn.addEventListener("click", () => {
      const open = mobileDrawer.classList.toggle("is-open");
      mobileDrawer.hidden = !open;
      mobileMenuBtn.setAttribute("aria-expanded", String(open));
    });

    mobileDrawer.querySelectorAll("a").forEach((link) => {
      link.addEventListener("click", () => {
        mobileDrawer.classList.remove("is-open");
        mobileDrawer.hidden = true;
        mobileMenuBtn.setAttribute("aria-expanded", "false");
      });
    });
  }

  // =========================================================================
  // 8. ANIMATION LOOP & INITIALIZATION
  // =========================================================================

  function tick(time) {
    renderHeroCapsule(time);
    renderMiniIllustrations(time);
    renderLabScene();
    requestAnimationFrame(tick);
  }

  applyLanguage("en");
  requestAnimationFrame(tick);
})();
