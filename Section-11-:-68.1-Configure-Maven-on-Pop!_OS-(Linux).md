<html>
<head></head>
<body>

<h2>📘 Configure Maven on Pop!_OS (Linux) – Study Notes</h2>
<hr>

<h3>🔹 Overview</h3>
<p>To use Maven on Pop!_OS, we need to:</p>
<ol>
  <li><p>Verify Maven installation</p></li>
  <li><p>Check Java installation</p></li>
  <li><p>Install Maven using APT</p></li>
  <li><p>Verify Maven setup</p></li>
  <li><p>(Optional) Configure JAVA_HOME</p></li>
</ol>

<hr>

<h2>🔹 Step 1: Verify Maven Installation</h2>
<p>Open <strong>Terminal</strong> and run:</p>

<pre><code>mvn --version
</code></pre>

<p>✅ If Maven is installed, you will see:</p>
<ul>
  <li><p>Maven version</p></li>
  <li><p>Maven home directory</p></li>
  <li><p>Java version</p></li>
  <li><p>Operating system details</p></li>
</ul>

<p>❌ If you see error like:</p>

<pre><code>Command 'mvn' not found
</code></pre>

<p>➡ Maven is NOT installed and needs to be installed.</p>

<hr>

<h2>🔹 Step 2: Verify Java Installation</h2>
<p>Maven requires Java to be installed.</p>

<p>Run command:</p>

<pre><code>java -version
</code></pre>

<p>✅ If Java is installed, output looks like:</p>
<ul>
  <li><p>openjdk version "11.x" or "17.x"</p></li>
</ul>

<p>❌ If Java is NOT installed:</p>

<pre><code>Command 'java' not found
</code></pre>

<p>➡ Install Java before installing Maven.</p>

<hr>

<h2>🔹 Step 3: Install Java (If Not Installed)</h2>
<p>Recommended Java version for Maven: <strong>OpenJDK 17</strong></p>

<pre><code>sudo apt update
sudo apt install openjdk-17-jdk
</code></pre>

<p>Verify Java again:</p>

<pre><code>java -version
</code></pre>

<hr>

<h2>🔹 Step 4: Install Maven on Pop!_OS</h2>
<p>Pop!_OS is Ubuntu-based, so Maven can be installed using APT.</p>

<pre><code>sudo apt update
sudo apt install maven
</code></pre>

<p>✔ This installs Maven system-wide.</p>

<hr>

<h2>🔹 Step 5: Verify Maven Installation</h2>
<p>After installation, run:</p>

<pre><code>mvn --version
</code></pre>

<p>OR</p>

<pre><code>mvn -version
</code></pre>

<h3>✔ Expected Output</h3>
<ul>
  <li><p>Apache Maven version</p></li>
  <li><p>Maven home directory</p></li>
  <li><p>Java version</p></li>
  <li><p>OS name (Linux)</p></li>
</ul>

<p>If output appears → Maven is successfully installed.</p>

<hr>

<h2>🔹 Step 6: (Optional) Configure JAVA_HOME</h2>
<p>Usually Pop!_OS configures JAVA_HOME automatically.</p>

<p>Check JAVA_HOME:</p>

<pre><code>echo $JAVA_HOME
</code></pre>

<p>If empty, find Java path:</p>

<pre><code>sudo update-alternatives --config java
</code></pre>

<p>Set JAVA_HOME manually:</p>

<pre><code>echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
</code></pre>

<hr>

<h2>🔹 Step 7: Test Maven with Sample Project</h2>
<p>Create a simple Maven project:</p>

<pre><code>mvn archetype:generate \
-DgroupId=com.example \
-DartifactId=demo \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DinteractiveMode=false
</code></pre>

<p>If build succeeds → Maven is fully working.</p>

<hr>

<h2>🔹 What Happens After Configuration?</h2>
<p>Maven can now:</p>
<ul>
  <li><p>Download dependencies automatically</p></li>
  <li><p>Compile Java projects</p></li>
  <li><p>Build JAR/WAR files</p></li>
  <li><p>Manage complete project lifecycle</p></li>
</ul>

<hr>

<h2>⭐ Key Takeaways</h2>
<ul>
  <li><p>Maven installation on Pop!_OS is done via APT.</p></li>
  <li><p>Java must be installed before Maven.</p></li>
  <li><p>No manual environment variables required in most cases.</p></li>
  <li><p><code>mvn --version</code> confirms successful installation.</p></li>
</ul>

<hr>

<h2>💡 Interview Tip</h2>
<p><strong>Common Question:</strong><br>
How do you install Maven on Linux?</p>

<p><strong>Answer Structure:</strong></p>
<ul>
  <li><p>Install Java</p></li>
  <li><p>Install Maven using package manager</p></li>
  <li><p>Verify using <code>mvn --version</code></p></li>
</ul>

<hr>

<h2>🚀 Bonus Practical Tip</h2>
<p>👉 Always open a <strong>new terminal</strong> after installing Java or Maven.<br>
Otherwise environment changes may not reflect.</p>

<hr>

</body>
</html>
