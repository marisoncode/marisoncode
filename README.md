import random, math, textwrap
import os; os.makedirs('assets',exist_ok=True); OUT='assets/'
SANS="'Segoe UI','SF Pro Display','Helvetica Neue',Arial,sans-serif"
MONO="'SFMono-Regular',Consolas,'Liberation Mono',Menlo,monospace"
def save(n,s): open(OUT+n,'w',encoding='utf-8').write(s)

# ---------------------------------------------------------------- HEADER (thunderstorm)
random.seed(7)
W,H=900,340
rain=''
for i in range(120):
    x=random.randint(-40,W+40); d=round(random.uniform(.6,1.3),2); dl=round(random.uniform(0,d),2)
    op=round(random.uniform(.2,.65),2); ln=random.randint(12,26)
    rain+=f'<line class="r" x1="{x}" y1="0" x2="{x-3}" y2="{ln}" stroke="#67E8F9" stroke-opacity="{op}" stroke-width="1.2" style="animation-duration:{d}s;animation-delay:-{dl}s"/>'
css='''
.r{animation:fall linear infinite}
@keyframes fall{from{transform:translate(0,-30px)}to{transform:translate(-30px,380px)}}
.d1{animation:drift 14s ease-in-out infinite alternate}
.d2{animation:drift 19s ease-in-out infinite alternate-reverse}
@keyframes drift{from{transform:translateX(-50px)}to{transform:translateX(50px)}}
.b1{opacity:0;animation:b1 7s linear infinite}
@keyframes b1{0%,38%{opacity:0}39%{opacity:1}40%{opacity:.1}41%{opacity:1}44%,100%{opacity:0}}
.f1{opacity:0;animation:f1 7s linear infinite}
@keyframes f1{0%,38%{opacity:0}39%{opacity:.28}40%{opacity:0}41%{opacity:.4}44%,100%{opacity:0}}
.b2{opacity:0;animation:b2 11s linear infinite}
@keyframes b2{0%,70%{opacity:0}71%{opacity:1}72%{opacity:.15}73%{opacity:1}76%,100%{opacity:0}}
.f2{opacity:0;animation:f2 11s linear infinite}
@keyframes f2{0%,70%{opacity:0}71%{opacity:.3}72%{opacity:0}73%{opacity:.4}76%,100%{opacity:0}}
.fl{animation:fl 4s ease-in-out infinite}
@keyframes fl{0%,100%{transform:translateY(0)}50%{transform:translateY(-9px)}}
.fl2{animation:fl 5s ease-in-out infinite;animation-delay:-1.5s}
.pulse{animation:pu 3s ease-in-out infinite}
@keyframes pu{0%,100%{opacity:.55}50%{opacity:1}}
'''
bolt=lambda pts,br:(f'<polyline points="{pts}" fill="none" stroke="#22D3EE" stroke-width="10" stroke-linejoin="round" opacity=".55" filter="url(#bl)"/>'
 f'<polyline points="{pts}" fill="none" stroke="#F0F9FF" stroke-width="2.6" stroke-linejoin="round"/>'
 f'<polyline points="{br}" fill="none" stroke="#F0F9FF" stroke-width="1.6" stroke-linejoin="round"/>')
header=f'''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {W} {H}" width="{W}" height="{H}" role="img" aria-label="Marison M - Agentic AI Developer">
<style>{css}</style>
<defs>
<linearGradient id="bg" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#02040A"/><stop offset=".6" stop-color="#0B1020"/><stop offset="1" stop-color="#1E1B4B"/></linearGradient>
<linearGradient id="tg" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#F8FAFC"/><stop offset=".5" stop-color="#A5F3FC"/><stop offset="1" stop-color="#C4B5FD"/></linearGradient>
<filter id="blur" x="-30%" y="-30%" width="160%" height="160%"><feGaussianBlur stdDeviation="22"/></filter>
<filter id="bl" x="-50%" y="-50%" width="200%" height="200%"><feGaussianBlur stdDeviation="5"/></filter>
<filter id="glow" x="-20%" y="-50%" width="140%" height="200%"><feGaussianBlur stdDeviation="7" result="g"/><feMerge><feMergeNode in="g"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
<clipPath id="c"><rect width="{W}" height="{H}" rx="22"/></clipPath>
</defs>
<g clip-path="url(#c)">
<rect width="{W}" height="{H}" fill="url(#bg)"/>
<g filter="url(#blur)"><g class="d1"><ellipse cx="170" cy="20" rx="260" ry="52" fill="#312E81" opacity=".75"/><ellipse cx="520" cy="0" rx="240" ry="48" fill="#1E1B4B"/></g>
<g class="d2"><ellipse cx="760" cy="15" rx="280" ry="55" fill="#312E81" opacity=".7"/><ellipse cx="330" cy="-5" rx="200" ry="40" fill="#0F172A"/></g></g>
<rect class="f1" width="{W}" height="{H}" fill="#A5F3FC"/>
<rect class="f2" width="{W}" height="{H}" fill="#C4B5FD"/>
<g class="b1">{bolt("205,0 178,64 204,72 160,150 190,158 132,262","160,150 118,178")}</g>
<g class="b2">{bolt("725,0 752,58 726,66 772,142 744,150 804,254","772,142 812,168")}</g>
{rain}
<g class="fl"><text x="450" y="170" text-anchor="middle" font-family="{SANS}" font-weight="800" font-size="88" letter-spacing="8" fill="url(#tg)" filter="url(#glow)">MARISON M</text></g>
<g class="fl2"><text x="450" y="222" text-anchor="middle" font-family="{SANS}" font-weight="700" font-size="22" letter-spacing="9" fill="#22D3EE">AGENTIC AI DEVELOPER</text>
<text x="450" y="256" text-anchor="middle" font-family="{MONO}" font-size="14" letter-spacing="4" fill="#94A3B8">MULTI-AGENT SYSTEMS  /  PYTHON  /  FASTAPI</text></g>
<rect x="300" y="296" width="300" height="2" rx="1" fill="#22D3EE" class="pulse"/>
</g></svg>'''
save('header.svg',header)

# ---------------------------------------------------------------- PIXELS (3D cubes + falling pixels)
random.seed(11)
W,H=900,260
pal=[('#A5F3FC','#22D3EE','#0891B2'),('#DDD6FE','#8B5CF6','#5B21B6'),('#C7D2FE','#6366F1','#3730A3')]
def cube(cx,cy,s,p):
    a=s*.866
    top=f'{cx},{cy-s} {cx+a:.1f},{cy-s/2:.1f} {cx},{cy} {cx-a:.1f},{cy-s/2:.1f}'
    left=f'{cx-a:.1f},{cy-s/2:.1f} {cx},{cy} {cx},{cy+s} {cx-a:.1f},{cy+s/2:.1f}'
    right=f'{cx},{cy} {cx+a:.1f},{cy-s/2:.1f} {cx+a:.1f},{cy+s/2:.1f} {cx},{cy+s}'
    return f'<polygon points="{top}" fill="{p[0]}"/><polygon points="{left}" fill="{p[1]}"/><polygon points="{right}" fill="{p[2]}"/>'
cubes=''
for i in range(15):
    cx=45+i*60; cy=150+38*math.sin(i*.65); s=random.choice([14,18,22,26,30]); p=pal[i%3]
    d=round(3+(i%4)*.8,1)
    cubes+=f'<g style="animation:fl {d}s ease-in-out infinite;animation-delay:-{i*.37:.2f}s" opacity=".95">{cube(cx,round(cy),s,p)}</g>'
drops=''
for i in range(46):
    x=random.randint(10,890); sz=random.choice([3,4,5,6,8]); d=round(random.uniform(3,7),1); dl=round(random.uniform(0,d),1)
    c=random.choice(['#22D3EE','#8B5CF6','#6366F1','#A5F3FC'])
    drops+=f'<rect x="{x}" y="0" width="{sz}" height="{sz}" fill="{c}" style="animation:fp {d}s linear infinite;animation-delay:-{dl}s"/>'
pix=f'''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {W} {H}" width="{W}" height="{H}" role="img" aria-label="Floating 3D pixels">
<style>
@keyframes fl{{0%,100%{{transform:translateY(0)}}50%{{transform:translateY(-14px)}}}}
@keyframes fp{{0%{{transform:translateY(-20px);opacity:0}}10%{{opacity:1}}85%{{opacity:.8}}100%{{transform:translateY(270px);opacity:0}}}}
</style>
<defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#0B1020"/><stop offset="1" stop-color="#030712"/></linearGradient><clipPath id="c"><rect width="{W}" height="{H}" rx="22"/></clipPath></defs>
<g clip-path="url(#c)"><rect width="{W}" height="{H}" fill="url(#g)"/>{drops}{cubes}</g></svg>'''
save('pixels.svg',pix)

# ---------------------------------------------------------------- CAROUSEL (neumorphic)
W,H=900,320
cards=[("01","Multi-Agent Systems","Supervisor and specialist agents that plan, delegate and share state.","agents","#22D3EE"),
("02","Tool-Using Agents","Agents wired to APIs, databases and MCP servers to finish real tasks.","tools","#8B5CF6"),
("03","RAG Pipelines","Embeddings and vector search for answers grounded in your data.","rag","#22D3EE"),
("04","Backend APIs","FastAPI, PostgreSQL, Redis and Docker behind every agent.","server","#8B5CF6"),
("05","LLM Workflows","Stateful multi-step flows with memory, retries and evals.","spark","#22D3EE")]
def icon(k,cx,cy,c):
    if k=='agents':
        return (f'<g stroke="{c}" stroke-width="2" fill="none"><line x1="{cx}" y1="{cy-12}" x2="{cx-12}" y2="{cy+9}"/><line x1="{cx}" y1="{cy-12}" x2="{cx+12}" y2="{cy+9}"/><line x1="{cx-12}" y1="{cy+9}" x2="{cx+12}" y2="{cy+9}"/></g>'
                f'<g fill="{c}"><circle cx="{cx}" cy="{cy-12}" r="5"/><circle cx="{cx-12}" cy="{cy+9}" r="5"/><circle cx="{cx+12}" cy="{cy+9}" r="5"/></g>')
    if k=='tools': return f'<text x="{cx}" y="{cy+6}" text-anchor="middle" font-family="{MONO}" font-weight="700" font-size="19" fill="{c}">&lt;/&gt;</text>'
    if k=='rag': return f'<circle cx="{cx-3}" cy="{cy-3}" r="9" fill="none" stroke="{c}" stroke-width="2.6"/><line x1="{cx+4}" y1="{cy+4}" x2="{cx+13}" y2="{cy+13}" stroke="{c}" stroke-width="3" stroke-linecap="round"/>'
    if k=='server': return ''.join(f'<rect x="{cx-12}" y="{cy-15+i*10}" width="24" height="7" rx="2" fill="none" stroke="{c}" stroke-width="1.8"/><circle cx="{cx+7}" cy="{cy-11.5+i*10}" r="1.3" fill="{c}"/>' for i in range(3))
    if k=='spark': return f'<polygon points="{cx},{cy-15} {cx+4},{cy-4} {cx+15},{cy} {cx+4},{cy+4} {cx},{cy+15} {cx-4},{cy+4} {cx-15},{cy} {cx-4},{cy-4}" fill="{c}"/>'
CW,STEP=270,290
def card(i,x,c):
    n,t,d,k,col=c
    lines=textwrap.wrap(d,25)
    desc=''.join(f'<text x="26" y="{162+j*20}" font-family="{SANS}" font-size="14" fill="#94A3B8">{l}</text>' for j,l in enumerate(lines))
    return (f'<g transform="translate({x},38)"><rect width="{CW}" height="228" rx="24" fill="url(#cg)" filter="url(#nm)"/>'
            f'<circle cx="56" cy="62" r="32" fill="#0A101D" stroke="#1B2540" stroke-width="2"/>{icon(k,56,62,col)}'
            f'<text x="{CW-24}" y="40" text-anchor="end" font-family="{MONO}" font-size="14" fill="#475569">{n}</text>'
            f'<text x="26" y="134" font-family="{SANS}" font-weight="700" font-size="21" fill="#F8FAFC">{t}</text>{desc}'
            f'<rect x="26" y="214" width="44" height="4" rx="2" fill="{col}" class="pu"/></g>')
strip=''.join(card(i,25+i*STEP,cards[i%5]) for i in range(8))
kf=''
holds=[0,-STEP,-2*STEP,-3*STEP,-4*STEP]
for i,v in enumerate(holds): kf+=f'{i*20}%,{i*20+16}%{{transform:translateX({v}px)}}'
kf+=f'100%{{transform:translateX({-5*STEP}px)}}'
dots=''.join(f'<circle class="dt" cx="{450-40+i*20}" cy="296" r="4" style="animation-delay:{i*4}s"/>' for i in range(5))
car=f'''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {W} {H}" width="{W}" height="{H}" role="img" aria-label="What I build">
<style>
.strip{{animation:slide 20s cubic-bezier(.65,0,.35,1) infinite}}
@keyframes slide{{{kf}}}
.pu{{animation:pu 2.6s ease-in-out infinite}}
@keyframes pu{{0%,100%{{opacity:.5}}50%{{opacity:1}}}}
.dt{{fill:#1E293B}}
@keyframes dot{{0%,19%{{fill:#22D3EE}}20%,100%{{fill:#1E293B}}}}
.dt{{animation:dot 20s linear infinite}}
</style>
<defs>
<linearGradient id="cg" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#141D33"/><stop offset="1" stop-color="#0D1424"/></linearGradient>
<filter id="nm" x="-20%" y="-20%" width="140%" height="140%"><feDropShadow dx="-7" dy="-7" stdDeviation="7" flood-color="#2A3a60" flood-opacity=".5" result="a"/><feDropShadow in="SourceGraphic" dx="8" dy="8" stdDeviation="8" flood-color="#000" flood-opacity=".75" result="b"/><feMerge><feMergeNode in="a"/><feMergeNode in="b"/></feMerge></filter>
<clipPath id="c"><rect width="{W}" height="{H}" rx="24"/></clipPath>
</defs>
<g clip-path="url(#c)"><rect width="{W}" height="{H}" fill="#0F1629"/><g class="strip">{strip}</g>{dots}</g></svg>'''
save('carousel.svg',car)

# ---------------------------------------------------------------- STACK MARQUEE
W,H=900,150
row1=[("Python","#22D3EE"),("FastAPI","#34D399"),("LangGraph","#8B5CF6"),("LangChain","#22D3EE"),("MCP","#F472B6"),("RAG","#FBBF24"),("Pydantic","#F472B6"),("Hugging Face","#FBBF24"),("Transformers","#8B5CF6")]
row2=[("PostgreSQL","#60A5FA"),("MongoDB","#34D399"),("Redis","#F87171"),("Docker","#38BDF8"),("Git","#FB923C"),("GitHub","#C4B5FD"),("React","#22D3EE"),("JavaScript","#FBBF24"),("Tailwind CSS","#38BDF8")]
def mrow(items,y):
    x=0; ch=''; 
    sized=[(t,c,int(52+len(t)*9.2)) for t,c in items]
    setw=sum(w+16 for _,_,w in sized)
    for rep in range(2):
        for t,c,wd in sized:
            ch+=(f'<g transform="translate({x},{y})"><rect width="{wd}" height="42" rx="21" fill="#111A2E" filter="url(#nc)"/><circle cx="22" cy="21" r="5" fill="{c}"/>'
                 f'<text x="38" y="26.5" font-family="{MONO}" font-size="15" fill="#E2E8F0">{t}</text></g>')
            x+=wd+16
    return ch,setw
c1,s1=mrow(row1,20); c2,s2=mrow(row2,84)
stack=f'''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {W} {H}" width="{W}" height="{H}" role="img" aria-label="Tech stack">
<style>
.m1{{animation:m1 {s1/45:.0f}s linear infinite}}
@keyframes m1{{from{{transform:translateX(0)}}to{{transform:translateX({-s1}px)}}}}
.m2{{animation:m2 {s2/38:.0f}s linear infinite}}
@keyframes m2{{from{{transform:translateX({-s2}px)}}to{{transform:translateX(0)}}}}
</style>
<defs>
<linearGradient id="fg" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#000"/><stop offset=".09" stop-color="#fff"/><stop offset=".91" stop-color="#fff"/><stop offset="1" stop-color="#000"/></linearGradient>
<mask id="fade"><rect width="{W}" height="{H}" fill="url(#fg)"/></mask>
<filter id="nc" x="-10%" y="-30%" width="120%" height="170%"><feDropShadow dx="-3" dy="-3" stdDeviation="3" flood-color="#2A3a60" flood-opacity=".5" result="a"/><feDropShadow in="SourceGraphic" dx="3" dy="3" stdDeviation="3" flood-color="#000" flood-opacity=".8" result="b"/><feMerge><feMergeNode in="a"/><feMergeNode in="b"/></feMerge></filter>
<clipPath id="c"><rect width="{W}" height="{H}" rx="24"/></clipPath>
</defs>
<g clip-path="url(#c)"><rect width="{W}" height="{H}" fill="#0F1629"/>
<g mask="url(#fade)"><g class="m1">{c1}</g><g class="m2">{c2}</g></g></g></svg>'''
save('stack.svg',stack)

# ---------------------------------------------------------------- FOOTER (flying + zoom)
random.seed(21)
W,H=900,300
stars=''
for i in range(70):
    y=random.randint(8,292); r=random.choice([1,1.4,1.8,2.4]); d=round(random.uniform(5,16),1); dl=round(random.uniform(0,d),1)
    c=random.choice(['#A5F3FC','#C4B5FD','#F8FAFC','#22D3EE'])
    stars+=f'<circle cx="{random.randint(900,980)}" cy="{y}" r="{r}" fill="{c}" style="animation:fly {d}s linear infinite;animation-delay:-{dl}s"/>'
rip=''.join(f'<circle cx="450" cy="140" r="130" fill="none" stroke="#22D3EE" stroke-width="1.5" style="transform-origin:450px 140px;animation:rip 6s ease-out infinite;animation-delay:{i*2}s;opacity:0"/>' for i in range(3))
foot=f'''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {W} {H}" width="{W}" height="{H}" role="img" aria-label="Let's build something intelligent">
<style>
@keyframes fly{{from{{transform:translateX(0)}}to{{transform:translateX(-1010px)}}}}
@keyframes rip{{0%{{transform:scale(.25);opacity:.7}}100%{{transform:scale(1.7);opacity:0}}}}
@keyframes zoom{{0%,100%{{transform:scale(1)}}50%{{transform:scale(1.07)}}}}
@keyframes plane{{from{{transform:translate(-80px,270px) rotate(-14deg)}}to{{transform:translate(990px,20px) rotate(-14deg)}}}}
@keyframes fl{{0%,100%{{transform:translateY(0)}}50%{{transform:translateY(-8px)}}}}
.z{{transform-origin:450px 140px;animation:zoom 4s ease-in-out infinite}}
.pl{{animation:plane 9s linear infinite}}
</style>
<defs>
<linearGradient id="bg" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#0B1020"/><stop offset="1" stop-color="#1E1B4B"/></linearGradient>
<linearGradient id="tg" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#A5F3FC"/><stop offset=".5" stop-color="#F8FAFC"/><stop offset="1" stop-color="#C4B5FD"/></linearGradient>
<linearGradient id="tr" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#22D3EE" stop-opacity="0"/><stop offset="1" stop-color="#22D3EE" stop-opacity=".9"/></linearGradient>
<filter id="glow" x="-20%" y="-50%" width="140%" height="200%"><feGaussianBlur stdDeviation="6" result="g"/><feMerge><feMergeNode in="g"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
<clipPath id="c"><rect width="{W}" height="{H}" rx="22"/></clipPath>
</defs>
<g clip-path="url(#c)"><rect width="{W}" height="{H}" fill="url(#bg)"/>{stars}{rip}
<g class="z"><text x="450" y="132" text-anchor="middle" font-family="{SANS}" font-weight="800" font-size="62" letter-spacing="6" fill="url(#tg)" filter="url(#glow)">LET'S BUILD</text>
<text x="450" y="178" text-anchor="middle" font-family="{SANS}" font-weight="700" font-size="22" letter-spacing="9" fill="#22D3EE">SOMETHING INTELLIGENT</text></g>
<text x="450" y="226" text-anchor="middle" font-family="{MONO}" font-size="14" letter-spacing="3" fill="#94A3B8">AGENTIC AI  /  MULTI-AGENT SYSTEMS  /  PYTHON</text>
<g class="pl"><rect x="-70" y="-1" width="62" height="2" fill="url(#tr)"/><polygon points="-6,0 24,-9 12,0 24,9" fill="#F8FAFC"/></g>
</g></svg>'''
save('footer.svg',foot)
print('ok')
