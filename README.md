name: Update profile
on:
  schedule:
    - cron: "30 0 * * *"
  workflow_dispatch:
  push:
    branches: [main]
    paths: [photo.png, ".github/workflows/update.yml"]
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 22
          package-manager-cache: false
      - name: Write the build script
        run: |
          cat > build.mjs <<'END_OF_BUILD'
          import { existsSync } from 'node:fs';
          import { readFile, writeFile, mkdir } from 'node:fs/promises';

          // ===== YOUR DETAILS =====
          const cfg = {
            "name": "Karan Kumar Soni",
            "username": "karansoni11",
            "role": "Cyber Security Student | Aspiring Full Stack Developer",
            "tagline": "Building. Learning. Growing.",
            "location": "Giridih, Jharkhand, India",
            "education": "B.Tech in Cyber Security, SISTec Gandhinagar, Bhopal",
            "email": "sonikaran926388@gmail.com",
            "linkedin": "https://www.linkedin.com/in/karankumar-soni",
            "photo": "photo.png",
            "instagram": "",
            "about": "I'm a B.Tech Cyber Security student who enjoys building real projects, solving problems and learning new technologies.",
            "commits": [
              "init: hello, I'm Karan",
              "learn: data structures & algorithms in C++",
              "feat: frontend development",
              "feat: backend development",
              "build: full stack web apps",
              "explore: AI and machine learning"
            ],
            "stack": {
              "Languages": [
                "C++",
                "JavaScript",
                "TypeScript"
              ],
              "Frontend": [
                "HTML",
                "CSS",
                "React.js",
                "Tailwind",
                "Vite"
              ],
              "Backend": [
                "Node.js",
                "Express",
                "REST API",
                "JWT"
              ],
              "Database": [
                "MongoDB",
                "Mongoose"
              ],
              "Tools": [
                "Git",
                "GitHub",
                "VS Code",
                "Postman",
                "Figma"
              ]
            },
            "featured": {
              "name": "SkillSwap",
              "repo": "",
              "description": "Student skill exchange platform: connect, teach each other and grow together.",
              "features": "Auth, profiles, skill exchange, connection requests. Real-time chat planned.",
              "tech": "React, Node, Express, MongoDB"
            }
          };

          // ===== scripts/lib.js =====
          const themes = {
            dark:  { bg:'#0d1117', line:'#3d2326', fg:'#f5e9e6', mute:'#a89390', accent:'#ff5a4f', lv:['#1c1416','#4a1215','#8e1b1e','#d42a2e','#ff6b5e'] },
            light: { bg:'#fdf3ee', line:'#f0d9cf', fg:'#2b1a17', mute:'#8a6d66', accent:'#d7191c', lv:['#f6e3db','#f4b6a6','#e8705c','#d7191c','#8e0f12'] }
          };

          // 3x5 pixel font: one octal digit (3 bits) per row
          const F = {A:'25755',B:'65656',C:'34443',D:'65556',E:'74647',F:'74644',G:'34553',H:'55755',I:'72227',J:'11152',K:'55655',L:'44447',M:'57755',N:'65555',O:'25552',P:'65644',Q:'25573',R:'65655',S:'34216',T:'72222',U:'55557',V:'55552',W:'55775',X:'55255',Y:'55222',Z:'71247',
            0:'75557',1:'26227',2:'61247',3:'61216',4:'55711',5:'74616',6:'34757',7:'71222',8:'75757',9:'75716','+':'02720','.':'00002','-':'00700','/':'11244','#':'57575',':':'02020','—':'00700',' ':'00000'};

          const esc = s => String(s).replace(/[&<>"']/g, c => `&#${c.charCodeAt(0)};`);
          const rect = (x,y,s,fill,delay,cls='sq') =>
            `<rect class="${cls}" x="${x}" y="${y}" width="${s}" height="${s}" rx="${s/5}" fill="${fill}"${delay===undefined?'':` style="animation-delay:${delay.toFixed(2)}s"`}/>`;
          const textWidth = (str,s) => str.length*4*s - s;

          /** Draw text as squares that build column by column. */
          function pixels(str, x, y, s, fill, start=0) {
            let out = '';
            [...str.toUpperCase()].forEach((ch,i) => [...(F[ch] ?? F[' '])].forEach((row,r) => {
              for (let c=0;c<3;c++) if (+row & (4>>c)) out += rect(x+(i*4+c)*s, y+r*s, s-1, fill, start+(i*4+c)*0.025+r*0.03);
            }));
            return out;
          }
          const text = (x,y,str,fill,size=14,extra='') => `<text x="${x}" y="${y}" fill="${fill}" font-size="${size}" ${extra}>${esc(str)}</text>`;
          function wrap(str, max) {
            return str.split(' ').reduce((a,w) => { const l=a.at(-1); if ((l+' '+w).trim().length>max) a.push(w); else a[a.length-1]=(l+' '+w).trim(); return a; }, ['']);
          }

          /** Card frame + the shared build > hold > clear > repeat loop. */
          function svg(t, w, h, body, label) {
            return `<svg xmlns="http://www.w3.org/2000/svg" width="${w}" height="${h}" viewBox="0 0 ${w} ${h}" role="img" aria-label="${esc(label)}">
          <style>text{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Helvetica,Arial,sans-serif}
          .sq{opacity:0;transform-box:fill-box;transform-origin:center;animation:life 12s ease-in-out infinite both}
          @keyframes life{0%{opacity:0;transform:scale(.2)}6%,82%{opacity:1;transform:scale(1)}90%,100%{opacity:0;transform:scale(.2)}}
          .noise{opacity:0;animation:noise 12s linear infinite both}
          @keyframes noise{0%{opacity:0}4%,18%{opacity:1}26%,100%{opacity:0}}
          .drop{opacity:0;animation:drop 12s ease-in infinite both}
          @keyframes drop{0%{opacity:0;transform:translateY(-40px)}7%,82%{opacity:1;transform:none}90%,100%{opacity:0}}
          .line{stroke-dasharray:1;animation:line 12s linear infinite both}
          @keyframes line{0%{stroke-dashoffset:1}30%,82%{stroke-dashoffset:0}92%,100%{stroke-dashoffset:1}}
          @media (prefers-reduced-motion:reduce){.sq,.drop{animation:none;opacity:1}.line{animation:none}.noise{animation:none}}</style>
          <rect x=".5" y=".5" width="${w-1}" height="${h-1}" rx="10" fill="${t.bg}" stroke="${t.line}"/>
          ${body}
          </svg>`;
          }

          // ===== scripts/github.js =====
          const QUERY = `query($login:String!,$after:String){ user(login:$login){
            pullRequests{totalCount} issues{totalCount}
            contributionsCollection{ totalCommitContributions contributionCalendar{ totalContributions weeks{ contributionDays{ date contributionCount weekday } } } }
            repositories(first:100,after:$after,ownerAffiliations:OWNER,privacy:PUBLIC,isFork:false,orderBy:{field:PUSHED_AT,direction:DESC}){
              totalCount pageInfo{hasNextPage endCursor}
              nodes{ name url description stargazerCount primaryLanguage{name} languages(first:20){edges{size node{name color}}} } } } }`;

          /** Returns null without a token. Throws on API errors so old, real assets are kept. */
          async function fetchStats(login, token) {
            if (!token) return null;
            let after = null, user; const repos = [];
            do {
              const res = await fetch('https://api.github.com/graphql', { method:'POST',
                headers:{ Authorization:`bearer ${token}`, 'User-Agent':'profile-readme' },
                body: JSON.stringify({ query:QUERY, variables:{ login, after } }) });
              const json = await res.json();
              if (!res.ok || json.errors) throw new Error(JSON.stringify(json.errors ?? json));
              user = json.data.user;
              repos.push(...user.repositories.nodes);
              const p = user.repositories.pageInfo; after = p.hasNextPage ? p.endCursor : null;
            } while (after);

            const cal = user.contributionsCollection.contributionCalendar;
            const days = cal.weeks.flatMap(w => w.contributionDays);
            let run = 0, longest = 0, longestStart = 0;
            days.forEach((d,k) => { run = d.contributionCount ? run+1 : 0; if (run > longest) { longest = run; longestStart = k-run+1; } });
            let i = days.length-1, current = 0;
            if (i >= 0 && !days[i].contributionCount) i--; // today is not over yet
            while (i >= 0 && days[i].contributionCount) { current++; i--; }

            const bytes = {};
            for (const r of repos) for (const e of r.languages.edges) {
              bytes[e.node.name] ??= { name:e.node.name, color:e.node.color || '#8b949e', size:0 };
              bytes[e.node.name].size += e.size;
            }
            return { repos, weeks:cal.weeks, current, longest, longestStart, commits: user.contributionsCollection.totalCommitContributions,
              contributions: cal.totalContributions, repoCount: user.repositories.totalCount,
              stars: repos.reduce((n,r) => n+r.stargazerCount, 0),
              prs: user.pullRequests.totalCount, issues: user.issues.totalCount,
              languages: Object.values(bytes).sort((a,b) => b.size-a.size) };
          }

          /** Split exactly 100 squares between the top languages (largest remainder). */
          function hundred(languages) {
            const top = languages.slice(0,5), rest = languages.slice(5).reduce((n,l) => n+l.size, 0);
            if (rest) top.push({ name:'Other', color:'#8b949e', size:rest });
            const total = top.reduce((n,l) => n+l.size, 0);
            if (!total) return [];
            const out = top.map(l => ({ ...l, n:Math.floor(l.size*100/total), rem:(l.size*100/total)%1 }));
            let left = 100 - out.reduce((n,l) => n+l.n, 0);
            [...out].sort((a,b) => b.rem-a.rem).forEach(l => { if (left-- > 0) l.n++; });
            return out;
          }

          // ===== scripts/sections.js =====

          const W = 840;
          const mono = 'style="font-family:ui-monospace,Consolas,monospace"';
          const title = (t,s) => `<rect x="24" y="24" width="10" height="10" fill="${t.accent}"/>` + text(42,34,s.toLowerCase(),t.fg,15,'font-weight="700"');

          /** 40x40 luminance values (0-255) from the photo, or null if there is no photo. */
          async function readPhoto(path) {
            if (!existsSync(path)) return null;
            const { default: sharp } = await import('sharp');
            const meta = await sharp(path).metadata();
            let img = sharp(path).rotate();
            if (meta.width === 1080 && meta.height === 1080) img = img.extract({ left:285, top:270, width:480, height:480 });
            return img.resize(40,40,{ fit:'cover', position:'attention' })
              .flatten({ background:'#000' }).greyscale().normalise().toColourspace('b-w').raw().toBuffer();
          }

          // keeps head, neck and shoulders and drops the busy background (fitted to this photo)
          const person = (x,y) => ((x-20)/11)**2 + ((y-15)/13.5)**2 <= 1 || (x>=14 && x<=27 && y>=24 && y<31) || (y>=31 && Math.abs(x-20) <= 9+(y-31)*2);

          function header(t, cfg, photo, mode) {
            let body = '';
            for (let y=0;y<40;y++) for (let x=0;x<40;x++) {
              let level = 0;
              if (photo && person(x,y)) { level = Math.min(4, Math.floor(photo[y*40+x]/52)); if (mode==='light') level = Math.max(1, 4-level); }
              body += rect(24+x*7, 24+y*7, 6, t.lv[level], (x+y)*0.03);
            }
            const [first, ...last] = cfg.name.split(' ');
            for (let x=0;x<21;x++) for (let y=0;y<7;y++) body += rect(330+x*23, 24+y*23, 20, t.lv[0], (x+y)*.03);
            body += pixels(first, 353, 47, 23, t.accent, 1.2);
            body += text(332,214,last.join(' '),t.fg,24,'font-weight="700"');
            body += text(332,242,cfg.role,t.fg,14,'font-weight="600"');
            body += text(332,266,cfg.tagline,t.mute,14);
            body += rect(332,281,9,t.accent,2) + text(348,290,cfg.location,t.mute,13);
            return svg(t, W, 328, body, `${cfg.name}. ${cfg.role}`);
          }

          function about(t, cfg) {
            let body = title(t,'about') + text(100,34,'git log --graph',t.mute,13,mono);
            const list = [...cfg.commits].reverse(), top = 70;
            body += `<path class="line" pathLength="1" d="M32 ${top}V${top+(list.length-1)*32}" stroke="${t.accent}" stroke-width="2"/>`;
            list.forEach((c,i) => {
              const hash = ((i+3)*2654435761 % 0xfffffff).toString(16).padStart(7,'0').slice(0,7);
              body += rect(25, top-7+i*32, 14, t.accent, i*.55);
              body += `<g class="sq" style="animation-delay:${(i*.55+.15).toFixed(2)}s">${text(54, top+5+i*32, hash, t.mute, 13, mono)}${text(122, top+5+i*32, (i ? '' : '(HEAD -> main) ')+c, t.fg, 13, mono)}</g>`;
            });
            return svg(t, W, top+list.length*32, body, `About: ${cfg.about}`);
          }

          function stack(t, cfg) {
            const short = { 'C++':'C++', JavaScript:'JS', TypeScript:'TS', HTML:'HTML', CSS:'CSS', 'React.js':'RE', Tailwind:'TW', Vite:'VITE', 'Node.js':'NODE', Express:'EX', 'REST API':'API', JWT:'JWT', MongoDB:'DB', Mongoose:'MG', Git:'GIT', GitHub:'GH', 'VS Code':'VS', Postman:'PM', Figma:'FG' };
            const all = Object.values(cfg.stack).flat();
            let body = title(t,'stack') + text(100,34,`ls ~/stack | wc -l  ${all.length}`,t.mute,13,mono);
            all.forEach((name,i) => {
              const x = 24+(i%7)*114, y = 56+Math.floor(i/7)*104, d = i*.15;
              const label = short[name] ?? name.slice(0,3), size = 6;
              body += `<g class="sq" style="animation-delay:${d.toFixed(2)}s"><rect x="${x}" y="${y}" width="106" height="94" rx="10" fill="${t.lv[0]}" stroke="${t.line}"/>${text(x+53, y+80, name, t.fg, 12, 'text-anchor="middle" font-weight="700"')}</g>`;
              body += pixels(label, x+53-textWidth(label,size)/2, y+20, size, t.accent, d+.2);
            });
            return svg(t, W, 56+Math.ceil(all.length/7)*104+14, body, 'Tech stack: '+all.join(', '));
          }

          function stats(t, s) {
            const items = [['Commits',s?.commits],['Pull requests',s?.prs],['Issues',s?.issues],['Stars',s?.stars],['Repositories',s?.repoCount]];
            const max = Math.max(1, ...items.map(([,v]) => v ?? 0));
            let body = title(t,'GitHub stats');
            items.forEach(([label,v],i) => {
              const cx = 92+i*164, str = v === undefined ? '—' : String(v);
              const n = v ? Math.max(1, Math.round(8*Math.log(v+1)/Math.log(max+1))) : 0; // log scale
              for (let k=0;k<8;k++) body += rect(cx-22, 200-k*14, 12, t.lv[0], 0);
              for (let k=0;k<n;k++) for (let c=0;c<3;c++) body += rect(cx-22+c*15, 200-k*14, 12, t.lv[1+Math.min(3,Math.floor(k/2))], i*.2+k*.15, 'drop');
              body += pixels(str, cx-textWidth(str,4)/2, 62, 4, t.fg, 1+i*.2) + text(cx, 232, label, t.mute, 13, 'text-anchor="middle"');
            });
            body += text(24, 260, s ? `Commits and ${s.contributions} total contributions cover the last 12 months.` : 'Awaiting first sync. Run the GitHub Action to load real data.', t.mute, 12);
            return svg(t, W, 276, body, 'GitHub stats: '+items.map(([l,v]) => `${l} ${v ?? 'not synced'}`).join(', '));
          }

          function languages(t, s) {
            const list = hundred(s?.languages ?? []);
            const cells = list.flatMap(l => Array(l.n).fill(l.color));
            let body = title(t,'Languages');
            for (let i=0;i<100;i++) body += rect(24+(i%25)*20, 66+Math.floor(i/25)*20, 16, cells[i] ?? t.lv[0], i*.03);
            list.forEach((l,i) => body += rect(560, 66+i*22, 12, l.color, 1+i*.2) + text(580, 77+i*22, `${l.name}  ${l.n}%`, t.fg, 13));
            if (!list.length) body += text(560, 108, 'Awaiting first sync', t.mute);
            return svg(t, W, 212, body, 'Languages: '+(list.map(l => `${l.name} ${l.n}%`).join(', ') || 'not synced'));
          }

          function streak(t, s) {
            let body = title(t,'Streak');
            const weeks = (s?.weeks ?? Array.from({length:53}, () => ({ contributionDays:Array.from({length:7},(_,weekday) => ({weekday,contributionCount:0})) }))).slice(-53);
            const max = Math.max(1, ...weeks.flatMap(w => w.contributionDays.map(d => d.contributionCount)));
            weeks.forEach((w,x) => w.contributionDays.forEach(d =>
              body += rect(24+x*15, 66+d.weekday*15, 12, t.lv[d.contributionCount ? Math.ceil(d.contributionCount*4/max) : 0], x*.05+d.weekday*.02)));
            let n = 0, day = 0;
            weeks.forEach((w,x) => w.contributionDays.forEach(d => {
              if (s?.longest && day >= s.longestStart && day < s.longestStart+s.longest)
                body += rect(24+x*15, 66+d.weekday*15, 12, '#ffb000', 3+(n++)*Math.min(.15, 4/s.longest));
              day++;
            }));
            body += text(24, 202, s ? `Current streak: ${s.current} days` : 'Current streak: awaiting sync', t.fg, 16, 'font-weight="600"');
            body += text(816, 202, s ? `Longest in the last year: ${s.longest} days` : '', t.mute, 14, 'text-anchor="end"');
            return svg(t, W, 220, body, s ? `Current streak ${s.current} days, longest ${s.longest}` : 'Streak not synced');
          }

          /** Featured project first, then up to 3 real public repositories. */
          function projectList(cfg, s) {
            const f = cfg.featured;
            const match = s?.repos.find(r => r.name.toLowerCase() === (f.repo || f.name).toLowerCase());
            const others = (s?.repos ?? []).filter(r => r !== match && r.name !== cfg.username)
              .sort((a,b) => b.stargazerCount-a.stargazerCount).slice(0,3)
              .map(r => ({ name:r.name, description:r.description || 'No description yet.', features:'', tech:r.primaryLanguage?.name || '', url:r.url }));
            const list = [{ ...f, url: match?.url || `https://github.com/${cfg.username}?tab=repositories` }, ...others];
            while (list.length < 4) list.push({ name:'Next build', description:'This slot fills with a public repository after sync.', features:'', tech:'', url:`https://github.com/${cfg.username}` });
            return list;
          }

          function project(t, p, n) {
            const short = p.name.length > 24 ? p.name.slice(0,23)+'.' : p.name;
            let body = pixels(short.replace(/_/g,'-'), 18, 20, Math.min(5, Math.floor(372/(short.length*4))), t.accent);
            wrap(p.description, 52).slice(0,3).forEach((l,i) => body += text(18, 70+i*19, l, t.fg, 13));
            wrap(p.features, 58).slice(0,2).forEach((l,i) => body += text(18, 132+i*17, l, t.mute, 12));
            body += text(18, 180, p.tech, t.mute, 12);
            for (let i=0;i<8;i++) body += rect(270+i*16, 170, 12, t.lv[1+((i+n)%4)], i*.12);
            return svg(t, 410, 196, body, `${p.name}: ${p.description}`);
          }

          function social(t, label) {
            let body = pixels(label, (260-textWidth(label,5))/2, 16, 5, t.fg);
            for (let i=0;i<15;i++) body += rect(24+i*14.5, 50, 9, t.lv[1+(i%4)], i*.08);
            return svg(t, 260, 72, body, label);
          }

          function footer(t, cfg) {
            const mono = 'style="font-family:ui-monospace,Consolas,monospace"';
            const lines = ['$ git add learning projects', '$ git commit -m "Building. Learning. Growing."', '$ git push origin main', 'Everything up-to-date'];
            let body = '';
            lines.forEach((l,i) => body += `<g class="sq" style="animation-delay:${i<3?i*.9:6.4}s">${text(24, 36+i*26, l, i>1?t.accent:t.fg, 14, mono)}</g>`);
            for (let i=0;i<50;i++) body += rect(24+i*15.9, 138, 12, t.lv[1+Math.floor(i/13)], 2.7+i*.07);
            body += `<g class="sq" style="animation-delay:7s">${text(24, 180, 'Thanks for visiting. Let’s build something together.', t.mute, 13, mono)}</g>`;
            return svg(t, W, 200, body, lines.join('; '));
          }

          // ===== BUILD =====

          const data = await readPhoto(cfg.photo);
          const token = process.env.GITHUB_TOKEN;
          if (process.env.CI && !token) throw new Error('GITHUB_TOKEN is missing');
          const live = await fetchStats(cfg.username, token);
          const projects = projectList(cfg, live);
          const socials = [['GitHub',`https://github.com/${cfg.username}`],['LinkedIn',cfg.linkedin],['Email',`mailto:${cfg.email}`], ...(cfg.instagram ? [['Instagram', cfg.instagram]] : [])];

          await mkdir('assets', { recursive:true });
          for (const [mode,t] of Object.entries(themes)) {
            const files = {
              header:header(t,cfg,data,mode), about:about(t,cfg), stack:stack(t,cfg), stats:stats(t,live),
              languages:languages(t,live), streak:streak(t,live), footer:footer(t,cfg),
              ...Object.fromEntries(projects.map((p,i) => [`project-${i+1}`, project(t,p,i)])),
              ...Object.fromEntries(socials.map(([l]) => [`social-${l.toLowerCase()}`, social(t,l)]))
            };
            for (const [name,content] of Object.entries(files)) await writeFile(`assets/${name}-${mode}.svg`, content);
          }

          // Dark is the fallback; light is used when the viewer's theme is light.
          const pic = (name, alt, width='100%') =>
            `<picture><source media="(prefers-color-scheme: light)" srcset="assets/${name}-light.svg"><img src="assets/${name}-dark.svg" alt="${esc(alt)}" width="${width}"></picture>`;
          const link = (url, inner) => `<a href="${esc(url)}">${inner}</a>`;
          const p = i => link(projects[i].url, pic(`project-${i+1}`, projects[i].name, '49%'));

          await writeFile('README.md', `<div align="center">

          ${pic('header', `${cfg.name}: ${cfg.role}`)}
          ${pic('about', cfg.about)}
          ${pic('stack', 'Tech stack: '+Object.values(cfg.stack).flat().join(', '))}
          ${pic('stats', 'GitHub statistics')}
          ${pic('languages', 'Languages used')}
          ${pic('streak', 'Contribution streak')}

          ${p(0)} ${p(1)}
          ${p(2)} ${p(3)}

          ${socials.map(([l,u]) => link(u, pic(`social-${l.toLowerCase()}`, l, `${Math.floor(94/socials.length)}%`))).join(' ')}

          ${pic('footer', 'git push: Building. Learning. Growing.')}

          </div>
          `);
          console.log(`Done. Stats: ${live ? 'live' : 'awaiting sync'}. Photo: ${data ? 'used' : 'placeholder'}.`);
          END_OF_BUILD
      - run: npm install --no-save --no-audit --no-fund sharp@0.34
      - run: node build.mjs
        env:
          GITHUB_TOKEN: ${{ github.token }}
      - run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add README.md assets
          git diff --cached --quiet || (git commit -m "chore: refresh profile" && git push)
