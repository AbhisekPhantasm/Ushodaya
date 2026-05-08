# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: home.spec.ts >> Home Page Comprehensive QA Scenario
- Location: test\home.spec.ts:5:5

# Error details

```
Test timeout of 600000ms exceeded.
```

```
Error: locator.scrollIntoViewIfNeeded: Test timeout of 600000ms exceeded.
Call log:
  - waiting for locator('footer, .elementor-location-footer').first()

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - link "Skip to content" [ref=e2] [cursor=pointer]:
    - /url: "#content"
  - generic [ref=e3]:
    - link "logo" [ref=e6] [cursor=pointer]:
      - /url: /
      - img "logo" [ref=e7]
    - navigation [ref=e11]:
      - list [ref=e13]:
        - listitem [ref=e14]:
          - link "Academics" [ref=e15] [cursor=pointer]:
            - /url: /academics/
            - text: Academics
            - img [ref=e16]
        - listitem [ref=e18]:
          - link "About Us" [ref=e19] [cursor=pointer]:
            - /url: /about-us/
        - listitem [ref=e20]:
          - link "Programs" [ref=e21] [cursor=pointer]:
            - /url: /programs/
        - listitem [ref=e22]:
          - link "Gallery" [ref=e23] [cursor=pointer]:
            - /url: /gallery/
        - listitem [ref=e24]:
          - link "Blogs" [ref=e25] [cursor=pointer]:
            - /url: /blogs/
        - listitem [ref=e26]:
          - link "Contact Us" [ref=e27] [cursor=pointer]:
            - /url: /contact-us/
        - listitem [ref=e28]:
          - link "More" [ref=e29] [cursor=pointer]:
            - /url: "#"
        - listitem [ref=e30]:
          - link "Admissions Open" [ref=e31] [cursor=pointer]:
            - /url: /admissions/
  - generic [ref=e32]:
    - generic [ref=e35]:
      - heading "Admissions Open for 2026-27" [level=2] [ref=e40]
      - heading "Shaping Future Leaders Through Quality Education" [level=2] [ref=e42]
      - heading "A trusted institution in Poranki, providing holistic education that nurtures academic excellence, character development, and lifelong learning skills for over two decades." [level=2] [ref=e44]
      - generic [ref=e46]:
        - link "Apply Now" [ref=e48] [cursor=pointer]:
          - /url: /admissions
          - generic [ref=e50]: Apply Now
        - link "Explore Our Programs" [ref=e52] [cursor=pointer]:
          - /url: /programs
          - generic [ref=e54]: Explore Our Programs
    - generic [ref=e60]:
      - heading "Our Programs" [level=2] [ref=e62]
      - heading "Discover our comprehensive range of educational programs designed to nurture young minds and foster holistic development at every stage of their learning journey." [level=2] [ref=e64]
      - generic [ref=e69]:
        - group "7 / 8" [ref=e70]:
          - generic [ref=e71]:
            - img [ref=e72]
            - generic [ref=e73]:
              - heading "360 Degree Learning" [level=2] [ref=e74]
              - paragraph [ref=e75]: Students have the opportunity to engage in the whole group, small groups, as well as individual pursuits.
              - link "Enquire Now" [ref=e76] [cursor=pointer]:
                - /url: /contact-us
        - group "8 / 8" [ref=e77]:
          - generic [ref=e78]:
            - img [ref=e79]
            - generic [ref=e80]:
              - heading "Social Service Camps" [level=2] [ref=e81]
              - paragraph [ref=e82]: Our social service camps serves the purpose of experiential learning involving physical and mental abilities.
              - link "Enquire Now" [ref=e83] [cursor=pointer]:
                - /url: /contact-us
        - group "1 / 8" [ref=e84]:
          - generic [ref=e85]:
            - img [ref=e86]
            - generic [ref=e87]:
              - heading "Schools" [level=2] [ref=e88]
              - paragraph [ref=e89]: We are dedicated towards excellence of knowledge and education. We also offer the best schooling experiences.
              - link "Enquire Now" [ref=e90] [cursor=pointer]:
                - /url: /contact-us
        - group "2 / 8" [ref=e91]:
          - generic [ref=e92]:
            - img [ref=e93]
            - generic [ref=e94]:
              - heading "Nursery Schools" [level=2] [ref=e95]
              - paragraph [ref=e96]: Our Nursery School is designed to get children ready for higher schooling along with unmatched facilities.
              - link "Enquire Now" [ref=e97] [cursor=pointer]:
                - /url: /contact-us
        - group "3 / 8" [ref=e98]:
          - generic [ref=e99]:
            - img [ref=e100]
            - generic [ref=e101]:
              - heading "Primary School" [level=2] [ref=e102]
              - paragraph [ref=e103]: We aim to give the best primary schooling for a stronger foundation by offering exclusive learning programmes.
              - link "Enquire Now" [ref=e104] [cursor=pointer]:
                - /url: /contact-us
        - group "4 / 8" [ref=e105]:
          - generic [ref=e106]:
            - img [ref=e107]
            - generic [ref=e108]:
              - heading "Sports" [level=2] [ref=e109]
              - paragraph [ref=e110]: We firmly believe that participation in sports is an essential part of the learning process of a child.
              - link "Enquire Now" [ref=e111] [cursor=pointer]:
                - /url: /contact-us
        - group "5 / 8" [ref=e112]:
          - generic [ref=e113]:
            - img [ref=e114]
            - generic [ref=e115]:
              - heading "Extra-curricular Activities" [level=2] [ref=e116]
              - paragraph [ref=e117]: Our school also conducts Extra-curricular activities like Yoga & meditation, specially designed for the students.
              - link "Enquire Now" [ref=e118] [cursor=pointer]:
                - /url: /contact-us
        - group "6 / 8" [ref=e119]:
          - generic [ref=e120]:
            - img [ref=e121]
            - generic [ref=e122]:
              - heading "Experienced Learning" [level=2] [ref=e123]
              - paragraph [ref=e124]: We conduct various character building activities, for students to strengthen their morals effectively.
              - link "Enquire Now" [ref=e125] [cursor=pointer]:
                - /url: /contact-us
        - group "7 / 8" [ref=e126]:
          - generic [ref=e127]:
            - img [ref=e128]
            - generic [ref=e129]:
              - heading "360 Degree Learning" [level=2] [ref=e130]
              - paragraph [ref=e131]: Students have the opportunity to engage in the whole group, small groups, as well as individual pursuits.
              - link "Enquire Now" [ref=e132] [cursor=pointer]:
                - /url: /contact-us
        - group "8 / 8" [ref=e133]:
          - generic [ref=e134]:
            - img [ref=e135]
            - generic [ref=e136]:
              - heading "Social Service Camps" [level=2] [ref=e137]
              - paragraph [ref=e138]: Our social service camps serves the purpose of experiential learning involving physical and mental abilities.
              - link "Enquire Now" [ref=e139] [cursor=pointer]:
                - /url: /contact-us
        - group "1 / 8" [ref=e140]:
          - generic [ref=e141]:
            - img [ref=e142]
            - generic [ref=e143]:
              - heading "Schools" [level=2] [ref=e144]
              - paragraph [ref=e145]: We are dedicated towards excellence of knowledge and education. We also offer the best schooling experiences.
              - link "Enquire Now" [ref=e146] [cursor=pointer]:
                - /url: /contact-us
        - group "2 / 8" [ref=e147]:
          - generic [ref=e148]:
            - img [ref=e149]
            - generic [ref=e150]:
              - heading "Nursery Schools" [level=2] [ref=e151]
              - paragraph [ref=e152]: Our Nursery School is designed to get children ready for higher schooling along with unmatched facilities.
              - link "Enquire Now" [ref=e153] [cursor=pointer]:
                - /url: /contact-us
    - generic [ref=e155]:
      - generic [ref=e158]:
        - heading "About Our School" [level=2] [ref=e160]
        - heading "About Sri Ushodaya" [level=2] [ref=e162]
        - heading "Sri Ushodaya school provides a nurturing environment for students to learn and grow. It fosters the friendship and prepares the students for the future. Students are able to learn new things and develop valuable life skills like discipline & punctuality. Sri Ushodaya is a vibrant place for kids to learn, improve, and grow with a supportive environment for both academics and personal development." [level=2] [ref=e164]
        - heading "Sri Ushodaya is known for their academic excellence, well-rounded education, state-of-the-art facilities, and also emphasizes leadership, discipline, and extra-curricular activities." [level=2] [ref=e166]
        - heading "Sri Ushodaya always maintains a strong relationship with the parents who play a crucial role in the child’s learning journey. Ultimately, Sri Ushodaya is the best platform for a child’s education." [level=2] [ref=e168]
      - generic [ref=e171]:
        - generic:
          - img "card icon"
        - generic [ref=e172]:
          - heading "Sri Ushodaya" [level=2] [ref=e174]
          - heading "Recognized Excellence" [level=2] [ref=e176]
    - generic [ref=e179]:
      - generic [ref=e180]:
        - img [ref=e182]
        - img [ref=e184]
        - img [ref=e186]
        - img [ref=e188]
        - img [ref=e190]
        - img [ref=e192]
        - img [ref=e194]
        - img [ref=e196]
        - img [ref=e198]
        - img [ref=e200]
      - generic [ref=e201]:
        - img [ref=e203]
        - img [ref=e205]
        - img [ref=e207]
        - img [ref=e209]
        - img [ref=e211]
        - img [ref=e213]
        - img [ref=e215]
        - img [ref=e217]
        - img [ref=e219]
        - img [ref=e221]
        - img [ref=e223]
        - img [ref=e225]
        - img [ref=e227]
        - img [ref=e229]
        - img [ref=e231]
        - img [ref=e233]
    - generic [ref=e239]:
      - group "1 / 4" [ref=e240]:
        - img [ref=e241]
      - group "2 / 4" [ref=e242]:
        - img [ref=e243]
      - group "3 / 4" [ref=e244]:
        - img [ref=e245]
      - group "4 / 4" [ref=e246]:
        - img [ref=e247]
      - group "1 / 4" [ref=e248]:
        - img [ref=e249]
      - group "2 / 4" [ref=e250]:
        - img [ref=e251]
      - group "3 / 4" [ref=e252]:
        - img [ref=e253]
      - group "4 / 4" [ref=e254]:
        - img [ref=e255]
      - group "1 / 4" [ref=e256]:
        - img [ref=e257]
      - group "2 / 4" [ref=e258]:
        - img [ref=e259]
      - group "3 / 4" [ref=e260]:
        - img [ref=e261]
      - group "4 / 4" [ref=e262]:
        - img [ref=e263]
    - generic [ref=e266]:
      - heading "Confidence that builds a brighter future" [level=2] [ref=e268]:
        - text: Confidence that builds a
        - text: brighter future
      - heading "Empowering kids with confidence to create a saucerful future." [level=2] [ref=e271]
      - heading "Get Started" [level=2] [ref=e274] [cursor=pointer]
    - generic [ref=e282]:
      - heading "Testimonials" [level=2] [ref=e284]
      - generic [ref=e287]:
        - generic [ref=e288]:
          - img [ref=e289]
          - generic [ref=e290]: I want to thank the school for shaping them into people they are today & for all things they've learned in relation to academics & life in general.
          - generic [ref=e291]: – Dharnitha's Parents – Vth Class
        - generic [ref=e292]:
          - img [ref=e293]
          - generic [ref=e294]: I would like to thank the school for helping shape them into who they are today and for everything they have learned, both academically and in life.
          - generic [ref=e295]: – Kannan’s Parents – Vth Class
  - generic:
    - list
  - generic [ref=e299]:
    - generic [ref=e300]:
      - generic [ref=e301]:
        - img "logo" [ref=e303]
        - heading "Schooling from Nursery to 10th Class with clear academics, a safe campus, and consistent learning support." [level=2] [ref=e305]
        - list [ref=e310]:
          - listitem [ref=e311]:
            - link "Facebook" [ref=e312] [cursor=pointer]:
              - /url: https://www.facebook.com/sriushodayagardenschool
              - img [ref=e313]
          - listitem [ref=e315]:
            - link "Instagram" [ref=e316] [cursor=pointer]:
              - /url: https://www.instagram.com/sriushodaya_poranki/
              - img [ref=e317]
      - generic [ref=e321]:
        - heading "Quick Links" [level=2] [ref=e323]
        - heading "Home" [level=2] [ref=e325]:
          - link "Home" [ref=e326] [cursor=pointer]:
            - /url: /
        - heading "About Us" [level=2] [ref=e328]:
          - link "About Us" [ref=e329] [cursor=pointer]:
            - /url: /about-us
        - heading "Admissions" [level=2] [ref=e331]:
          - link "Admissions" [ref=e332] [cursor=pointer]:
            - /url: /admissions
            - text: Admissions
        - heading "Academics" [level=2] [ref=e334]:
          - link "Academics" [ref=e335] [cursor=pointer]:
            - /url: /academics
        - heading "Gallery" [level=2] [ref=e337]:
          - link "Gallery" [ref=e338] [cursor=pointer]:
            - /url: /gallery
        - heading "Blogs" [level=2] [ref=e340]:
          - link "Blogs" [ref=e341] [cursor=pointer]:
            - /url: /blogs
            - text: Blogs
        - heading "Contact us" [level=2] [ref=e343]:
          - link "Contact us" [ref=e344] [cursor=pointer]:
            - /url: /contact-us
      - generic [ref=e345]:
        - heading "Legal Pages" [level=2] [ref=e347]:
          - link "Legal Pages" [ref=e348] [cursor=pointer]:
            - /url: "#"
        - heading "Privacy and Policy" [level=2] [ref=e350]:
          - link "Privacy and Policy" [ref=e351] [cursor=pointer]:
            - /url: /privacy-policy
      - generic [ref=e352]:
        - heading "Contact" [level=2] [ref=e354]
        - heading "Opp Capital Hospital,Sri Ushodaya School Road, Lakshmipuram Colony, Poranki, Vijayawada, 521137, Andhra Pradesh" [level=2] [ref=e356]:
          - link "Opp Capital Hospital,Sri Ushodaya School Road, Lakshmipuram Colony, Poranki, Vijayawada, 521137, Andhra Pradesh" [ref=e357] [cursor=pointer]:
            - /url: "#"
        - heading "+91-7075301301" [level=2] [ref=e359]:
          - link "+91-7075301301" [ref=e360] [cursor=pointer]:
            - /url: "#"
        - heading "+91 9666582119" [level=2] [ref=e362]:
          - link "+91 9666582119" [ref=e363] [cursor=pointer]:
            - /url: "#"
            - text: +91 9666582119
        - heading "office@sriushodaya.com" [level=2] [ref=e365]:
          - link "office@sriushodaya.com" [ref=e366] [cursor=pointer]:
            - /url: "#"
    - generic [ref=e369]:
      - generic [ref=e370]:
        - heading "Admissions Open" [level=2] [ref=e372]
        - paragraph [ref=e374]: Start your child’s journey with a school that supports learning, confidence, and growth.
      - link "Apply Now" [ref=e377] [cursor=pointer]:
        - /url: /admissions
        - generic [ref=e379]: Apply Now
    - generic [ref=e384]:
      - heading "© 2026 Focus. All rights reserved." [level=2] [ref=e386]
      - heading "Designed and Conceptualised by Phantasm Solutions" [level=2] [ref=e388]:
        - text: Designed and Conceptualised by
        - link "Phantasm Solutions" [ref=e389] [cursor=pointer]:
          - /url: https://phantasm.in
  - generic [ref=e390]: desktop
```

# Test source

```ts
  1   | import { test, expect } from '@playwright/test';
  2   | import * as fs from 'fs';
  3   | import * as path from 'path';
  4   | 
  5   | test('Home Page Comprehensive QA Scenario', async ({ page }, testInfo) => {
  6   |   test.setTimeout(600000); // 10 minutes
  7   |   const pageName = 'Home Page';
  8   |   const url = 'https://ushodaya.phantasm.solutions/';
  9   |   const bugs: any[] = [];
  10  | 
  11  |   const logBug = (issue: string, expected: string, actual: string, severity: string) => {
  12  |     bugs.push({ page: pageName, issue, expected, actual, severity });
  13  |   };
  14  | 
  15  |   const snap = async (label: string) => {
  16  |     const ss = await page.screenshot({ fullPage: false });
  17  |     await testInfo.attach(label, { body: ss, contentType: 'image/png' });
  18  |   };
  19  | 
  20  |   page.on('console', msg => {
  21  |     if (msg.type() === 'error') logBug('Console Error', 'Clean console', msg.text(), 'Medium');
  22  |   });
  23  | 
  24  |   console.log(`Navigating to: ${url}`);
  25  |   await page.goto(url, { waitUntil: 'domcontentloaded', timeout: 60000 });
  26  |   await page.waitForTimeout(1000);
  27  | 
  28  |   // SS 1: Initial page load
  29  |   await snap('1 - Home Page Loaded');
  30  | 
  31  |   // PAGE WALKTHROUGH (video)
  32  |   await test.step('Page Walkthrough', async () => {
  33  |     console.log('--- PAGE WALKTHROUGH ---');
  34  |     await page.evaluate(async () => {
  35  |       for (let i = 0; i < document.body.scrollHeight; i += 400) {
  36  |         window.scrollTo(0, i);
  37  |         await new Promise(r => setTimeout(r, 20));
  38  |       }
  39  |       window.scrollTo(0, 0);
  40  |     });
  41  |     await page.waitForTimeout(500);
  42  |   });
  43  | 
  44  |   // FOOTER LINKS DYNAMIC VALIDATION
  45  |   await test.step('Footer Links Dynamic Validation', async () => {
  46  |     console.log('--- DYNAMIC FOOTER VALIDATION ---');
  47  |     
  48  |     // 1. Scroll to footer
  49  |     const footer = page.locator('footer, .elementor-location-footer').first();
> 50  |     await footer.scrollIntoViewIfNeeded();
      |                  ^ Error: locator.scrollIntoViewIfNeeded: Test timeout of 600000ms exceeded.
  51  |     await page.waitForTimeout(1000);
  52  |     await snap('Footer Section View');
  53  | 
  54  |     // 2. Capture all footer links dynamically
  55  |     const footerLinks = await page.locator('footer a, .elementor-location-footer a').all();
  56  |     console.log(`- Found ${footerLinks.length} footer links.`);
  57  | 
  58  |     const testedHrefs = new Set<string>();
  59  | 
  60  |     for (let i = 0; i < footerLinks.length; i++) {
  61  |       const link = footerLinks[i];
  62  |       let linkText = 'Link';
  63  |       try { linkText = (await link.innerText()).trim() || `Link ${i+1}`; } catch(e) {}
  64  |       
  65  |       const href = await link.getAttribute('href').catch(() => null);
  66  | 
  67  |       if (!href || href === '#' || href.startsWith('mailto:') || href.startsWith('tel:')) continue;
  68  |       if (testedHrefs.has(href)) continue; 
  69  |       testedHrefs.add(href);
  70  | 
  71  |       await test.step(`Validating Footer Link: ${linkText}`, async () => {
  72  |         console.log(`  - Testing: [${linkText}] -> ${href}`);
  73  |         
  74  |         // A. Visibility & Href
  75  |         await expect.soft(link, `Link "${linkText}" should be visible`).toBeVisible();
  76  |         expect.soft(href, `Link "${linkText}" should have href`).toBeTruthy();
  77  | 
  78  |         // B. Navigation
  79  |         try {
  80  |           await link.evaluate(node => node.scrollIntoView({ block: 'center' }));
  81  |           await page.waitForTimeout(500);
  82  |           
  83  |           // Use a promise to catch navigation or timeout
  84  |           await Promise.all([
  85  |             page.waitForNavigation({ waitUntil: 'domcontentloaded', timeout: 15000 }).catch(() => {}),
  86  |             link.click({ timeout: 10000 }).catch(() => link.evaluate(el => (el as HTMLElement).click()))
  87  |           ]);
  88  |           
  89  |           await page.waitForTimeout(2000);
  90  |           
  91  |           const currentUrl = page.url();
  92  |           const pageTitle = await page.title();
  93  |           console.log(`    -> Landed on: ${pageTitle} (${currentUrl})`);
  94  |           
  95  |           expect.soft(currentUrl, `Navigation check for ${linkText}`).not.toBe(url);
  96  |           await snap(`Footer Nav: ${linkText}`);
  97  | 
  98  |         } catch (err) {
  99  |           console.log(`    -> Navigation Error for ${linkText}: ${err.message}`);
  100 |         } finally {
  101 |           // Always return home
  102 |           await page.goto(url, { waitUntil: 'domcontentloaded', timeout: 30000 }).catch(() => {});
  103 |           await footer.scrollIntoViewIfNeeded().catch(() => {});
  104 |         }
  105 |       });
  106 |     }
  107 |   });
  108 | 
  109 |   if (bugs.length > 0) {
  110 |     const resultsDir = path.join(process.cwd(), 'qa-results');
  111 |     if (!fs.existsSync(resultsDir)) fs.mkdirSync(resultsDir, { recursive: true });
  112 |     let report = '';
  113 |     for (const bug of bugs) report += `| ${bug.page} | ${bug.severity} | ${bug.issue} | ${bug.expected} | ${bug.actual} |\n`;
  114 |     fs.appendFileSync(path.join(resultsDir, 'bug_report.md'), report);
  115 |   }
  116 | });
  117 | 
```