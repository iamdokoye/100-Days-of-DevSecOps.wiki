<h1>Day 1 – Introduction to DevSecOps</h1>
<h2>🌍 What is DevSecOps?</h2>
<p>DevSecOps is the practice of integrating security into every stage of the DevOps lifecycle — from planning, coding, building, testing, releasing, and operating.</p>
<p>Instead of treating security as a final checkpoint before deployment, DevSecOps ensures:</p>
<ul>
<li>
<p><strong>Security is continuous</strong> (baked into CI/CD pipelines).</p>
</li>
<li>
<p><strong>Security is automated</strong> (tools handle scanning, compliance, and enforcement).</p>
</li>
<li>
<p><strong>Security is everyone’s responsibility</strong> (not just the security team).</p>
</li>
</ul>
<p>In short: <strong>Shift Left</strong> — catch security issues earlier, when they are cheaper and easier to fix.</p>
<hr>
<h2>🔑 Why DevSecOps?</h2>
<ul>
<li>
<p>Software moves too fast for manual security checks.</p>
</li>
<li>
<p>Security needs to keep pace with DevOps automation.</p>
</li>
<li>
<p>Modern systems (cloud, containers, Kubernetes) create new attack surfaces.</p>
</li>
<li>
<p>Breaches are costly — prevention must be part of the workflow.</p>
</li>
</ul>
<hr>
<h2>🛠 DevOps vs DevSecOps</h2>

Aspect | DevOps | DevSecOps
-- | -- | --
Goal | Faster delivery | Faster + secure delivery
Focus | Automation & collaboration | Automation + security by design
Security Role | Post-deployment check | Integrated at every stage
Example | CI/CD without checks | CI/CD with vulnerability scanning, secrets checks, policy enforcement


<hr>
<h2>📦 DevSecOps Pipeline (High-Level)</h2>
<ol>
<li>
<p><strong>Code</strong> → Static Application Security Testing (SAST), secrets detection.</p>
</li>
<li>
<p><strong>Build</strong> → Dependency &amp; container image scanning.</p>
</li>
<li>
<p><strong>Test</strong> → Dynamic Application Security Testing (DAST), infrastructure testing.</p>
</li>
<li>
<p><strong>Release</strong> → Policy checks, compliance validation.</p>
</li>
<li>
<p><strong>Deploy</strong> → Kubernetes/Cloud security hardening.</p>
</li>
<li>
<p><strong>Operate/Monitor</strong> → Runtime threat detection (Falco, monitoring, logging).</p>
</li>
</ol>
<hr>
<h2>📘 Key Concepts to Remember</h2>
<ul>
<li>
<p><strong>Shift Left Security</strong> – security earlier in the pipeline.</p>
</li>
<li>
<p><strong>Continuous Security</strong> – part of CI/CD, not after.</p>
</li>
<li>
<p><strong>Automation First</strong> – remove manual bottlenecks.</p>
</li>
<li>
<p><strong>Shared Responsibility</strong> – dev, ops, and security collaborate.</p>
</li>
</ul>
<hr>
<h2>🔗 References / Learning Resources</h2>
<ul>
<li>
<p><a href="https://owasp.org/www-project-devsecops-guideline/">OWASP DevSecOps Guideline</a></p>
</li>
<li>
<p><a href="https://aws.amazon.com/what-is/devsecops/">DevSecOps on AWS</a></p>
</li>
<li>
<p><a href="https://learn.microsoft.com/en-us/devops/operate/security-in-devops">Security in DevSecOps</a></p>
</li>
</ul>
<hr>
<h2>✅ Task for Today</h2>
<ul>
<li>
<p>Write your own <strong>definition of DevSecOps</strong> in your notes.</p>
</li>
<li>
<p>Identify where in your workflow security currently happens (beginning, middle, or end).</p>
</li>
<li>
<p>Pick one tool from the OWASP guide you’ll explore later in the challenge.</p>
</li>
</ul>