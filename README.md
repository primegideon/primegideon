<div align="center">
  <img src="assets/hero-art.png" alt="Creation of Adam ASCII Art" width="100%" />
  <br><br>
  <a href="https://github.com/primegideon">
    <img src="https://komarev.com/ghpvc/?username=primegideon&label=Profile+Views&style=flat&color=007ec6" alt="Profile Views" height="22" />
  </a>&nbsp;
  <a href="https://github.com/primegideon?tab=followers">
    <img src="https://img.shields.io/github/followers/primegideon?label=Followers&style=flat&logo=github&color=007ec6" alt="Followers" height="22" />
  </a>&nbsp;
  <img src="https://img.shields.io/badge/Status-Leveling_Up-007ec6?style=flat" alt="Status: Leveling Up" height="22" />
  <br><br>
  <img src="assets/flux-divider.svg" alt="Divider" width="850" />
</div>

<h3 align="center" id="about">About Me</h3>

```sql
-- models/marts/profile.sql
-- Background, core stack, and active learning roadmap.

WITH learning AS (
    SELECT 'Google Data Analytics Certificate'           AS program, 'Coursera'        AS provider, 'done' AS status UNION ALL
    SELECT 'Future AWS Agentic AI Business Professional' AS program, 'Udacity · AWS'   AS provider, 'done' AS status UNION ALL
    SELECT 'Fullstack Development (Python)'              AS program, 'STARTOCODE'      AS provider, 'done' AS status UNION ALL
    SELECT 'Data Science & Cloud Computing'              AS program, 'Thrive Africa'   AS provider, 'done' AS status UNION ALL
    SELECT 'Professional Data Engineer in Python'        AS program, 'DataCamp'        AS provider, 'live' AS status UNION ALL
    SELECT 'Analytics Engineer Roadmap'                  AS program, 'Analyst Builder' AS provider, 'soon' AS status
)

SELECT
    'BSc Actuarial Science (Final Year)'        AS education,
    'Data & Analytics Engineering'              AS focus,
    ARRAY['Python', 'SQL', 'dbt', 'AWS']        AS core_stack,
    ARRAY['Basketball', 'YouTube Music']        AS off_duty,
    (SELECT ARRAY_AGG(program) FROM learning)   AS certifications;
```

<div align="center">
  <img src="assets/flux-divider.svg" alt="Divider" width="850" />
</div>

<div align="center">
  <h4>Tools &amp; Technologies</h4>
  <p>
    <img src="assets/icons/python.svg" alt="Python" title="Python" width="48" height="48" />&nbsp;
    <img src="assets/icons/bash.svg" alt="Bash / Shell" title="Bash / Shell" width="48" height="48" />&nbsp;
    <img src="assets/icons/git.svg" alt="Git" title="Git" width="48" height="48" />&nbsp;
    <img src="assets/icons/github.svg" alt="GitHub" title="GitHub" width="48" height="48" />&nbsp;
    <img src="assets/icons/vscode.svg" alt="VS Code" title="VS Code" width="48" height="48" />&nbsp;
    <img src="assets/icons/antigravity.svg" alt="Antigravity" title="Antigravity" width="48" height="48" />&nbsp;
    <img src="assets/icons/bob.svg" alt="IBM Bob" title="IBM Bob" width="48" height="48" />&nbsp;
    <img src="assets/icons/aws.svg" alt="AWS" title="AWS" width="48" height="48" />
    <br><br>
    <img src="assets/icons/docker.svg" alt="Docker" title="Docker" width="48" height="48" />&nbsp;
    <img src="assets/icons/dbt.svg" alt="dbt" title="dbt" width="48" height="48" />&nbsp;
    <img src="assets/icons/duckdb.svg" alt="DuckDB" title="DuckDB" width="48" height="48" />&nbsp;
    <img src="assets/icons/fabric.svg" alt="Microsoft Fabric" title="Microsoft Fabric" width="48" height="48" />&nbsp;
    <img src="assets/icons/looker.svg" alt="Looker Studio" title="Looker Studio" width="48" height="48" />&nbsp;
    <img src="assets/icons/excel.svg" alt="Microsoft Excel" title="Microsoft Excel" width="48" height="48" />&nbsp;
    <img src="assets/icons/quick.svg" alt="Amazon Quick" title="Amazon Quick" width="48" height="48" />&nbsp;
    <img src="assets/icons/evidence.svg" alt="Evidence.dev" title="Evidence.dev" width="48" height="48" />
  </p>
  <img src="assets/flux-divider.svg" alt="Divider" width="850" />
</div>

<div align="center">
  <h3 id="stats">Commit Chronicles</h3>
  <a href="https://github.com/primegideon">
    <img src="https://github-readme-streak-stats.herokuapp.com/?user=primegideon&theme=dark&hide_border=true&background=0D1117&ring=B362FF&fire=00FFFF&currStreakNum=B362FF&currStreakLabel=00FFFF&sideNums=7FB5E0&sideLabels=58A6FF&dates=3FB950" alt="GitHub Streak" />
  </a>
  <br><br>
  <img src="assets/flux-divider.svg" alt="Divider" width="850" />
</div>

<div align="center">
  <h3 id="now-playing">Now Playing</h3>
  <img src="https://now-playing-rho.vercel.app/api/nowplaying" alt="Now Playing" width="740" />
  <br><br>
  <a href="https://now-playing-rho.vercel.app/api/yt">
    <img src="https://img.shields.io/badge/Open_on-YouTube_Music-FF0000?style=for-the-badge&logo=youtube-music&logoColor=white&labelColor=0d1117" alt="Open on YouTube Music" />
  </a>
  <br><br>
  <img src="assets/flux-divider.svg" alt="Divider" width="850" />
</div>

<div align="center">
  <h3 id="connect">Let's Connect</h3>
  <a href="mailto:gideon.owusu006@stu.ucc.edu.gh">
    <img src="https://skillicons.dev/icons?i=gmail&theme=dark" alt="Gmail" title="Gmail" width="42" height="42" />
  </a>&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/gideon-amoah09/">
    <img src="https://skillicons.dev/icons?i=linkedin&theme=dark" alt="LinkedIn" title="LinkedIn" width="42" height="42" />
  </a>&nbsp;&nbsp;
  <a href="https://discord.com/users/1398645526433366078">
    <img src="https://skillicons.dev/icons?i=discord&theme=dark" alt="Discord" title="Discord" width="42" height="42" />
  </a>
  <br><br>
  <sub>See pinned repositories below for featured projects.</sub>
</div>
