<h1>Installation</h1>
<span style="font-weight: 400;">Horrila is a remarkable open-source web application that has been built using the versatile Python framework, Django. Being compatible with all operating systems that support Python, this application can be easily installed on any platform. </span>

<span style="font-weight: 400;">If you wish to enjoy its remarkable features and benefits, follow these simple steps to install the application on your preferred platform.</span>

<iframe title="YouTube video player" src="https://www.youtube.com/embed/l_8h3BHSQ5g" width="560" height="315" frameborder="0" allowfullscreen="allowfullscreen"></iframe>
<h2 id="windows">Windows</h2>
<span style="font-weight: 400;">Django is a high-level Python web framework that enables rapid development of secure and scalable web applications. It is a popular choice among web developers due to its scalability, flexibility, and its ease of use. </span>

<span style="font-weight: 400;">Prerequisites:</span>

<span style="font-weight: 400;">Before installing Django, you need to ensure that you have the following software installed on your Windows system:</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Python 3.x or later</span></li>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">pip package manager</span></li>
</ul>
<span style="font-weight: 400;">If you don't have Python installed, you can download and install it from the official Python website (https://www.python.org/downloads/). After installing Python, you can install pip by running the following command in your command prompt:</span>
<pre><code class="language-bash">python -m ensurepip --default-pip</code></pre>
<h3><span style="font-weight: 400;">Installing Django:</span></h3>
<span style="font-weight: 400;">Once you have Python and pip installed, you can proceed with installing Django. There are different ways to install Django, but the easiest way is to use pip. You can install Django using pip by following these steps:</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Open your command prompt</span></li>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Type the following command</span></li>
</ul>
<pre><code class="language-bash">pip install Django</code></pre>
<ul>
 	<li><span style="font-weight: 400;">Press Enter and wait for Django to be installed. This may take a few minutes.</span></li>
 	<li><span style="font-weight: 400;">Verifying the Django installation</span></li>
</ul>
<span style="font-weight: 400;">After installing Django, you need to verify that it is correctly installed. You can do this by running the following command in your command prompt.</span>
<pre><code class="language-bash">django-admin --version</code></pre>
<span style="font-weight: 400;">If Django is installed correctly, the version number will be displayed in your command prompt correctly.</span>
<h3><span style="font-weight: 400;">Installing Horilla:</span></h3>
<span style="font-weight: 400;">Horilla is an open-source web application built using the Django framework. In order to install Horilla, you first need to have Python and Django installed on your system. Additionally, you should also have Git installed on your system to clone the Horilla repository.</span>

<span style="font-weight: 400;">Follow the steps below to install Horilla:</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Clone the Horilla repository</span></li>
</ul>
<span style="font-weight: 400;">Open your command prompt and navigate to the directory where you want to clone the Horilla repository. Once you are in the desired directory, run the following command:</span>
<pre><code class="language-bash">git clone https://github.com/horilla-opensource/horilla.git</code></pre>
<span style="font-weight: 400;">This will clone the Horilla repository to your system.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Install the required Python packages</span></li>
</ul>
<span style="font-weight: 400;">Navigate to the Horilla directory using the following command:</span>
<pre><code class="language-bash">cd horilla</code></pre>
<span style="font-weight: 400;">Once you are inside the Horilla project directory, install the required Python packages using the following command:</span>
<pre><code class="language-bash">pip install -r requirements.txt</code></pre>
<span style="font-weight: 400;">This command will install all the necessary Python packages required by the Horilla application.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Setup the database</span></li>
</ul>
<span style="font-weight: 400;">Now that you have installed the required packages, it's time to set up the database. Run the following commands to create the necessary tables:</span>
<pre><code class="language-bash">python manage.py makemigrations
python manage.py migrate
</code></pre>
<span style="font-weight: 400;">This will create the required tables in your database.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Create the admin employee user</span></li>
</ul>
<span style="font-weight: 400;">Next, you need to create an admin user for the Horilla application. Run the following command to create an admin user:</span>
<pre><code class="language-bash">python manage.py createhorillauser</code></pre>
<span style="font-weight: 400;">Follow the prompts to enter the details for the admin user.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Run the Horilla application</span></li>
</ul>
<span style="font-weight: 400;">Now that you have completed all the necessary steps, you can run the Horilla application. To start the Horilla application, run the following command: </span>
<pre><code class="language-bash">python manage.py runserver
</code></pre>
<span style="font-weight: 400;">This will start the Horilla application on your local server. You can access the application by opening your web browser and navigating to http://localhost:8000/. </span>

<span style="font-weight: 400;">Congratulations! You have successfully installed and set up Horilla on your system.</span>

&nbsp;
<h2 id="ubuntu">Ubuntu</h2>
<ul>
 	<li><span style="font-weight: 400;">Update and upgrade your system</span></li>
</ul>
<span style="font-weight: 400;">Before you install any new software on your Ubuntu system, it's always a good idea to update your system first. Open your terminal and run the following commands:</span>
<pre><code class="language-bash">sudo apt update
sudo apt upgrade
</code></pre>
<span style="font-weight: 400;">This will update and upgrade your system.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Install Python and Pip</span></li>
</ul>
<span style="font-weight: 400;">Django is built using Python, so you need to have Python and Pip installed on your system. Run the following command to install Python and Pip:</span>
<pre><code class="language-bash">sudo apt install python3 python3-pip</code></pre>
<span style="font-weight: 400;">This will install Python and Pip in your system</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Install Django</span></li>
</ul>
<span style="font-weight: 400;">Now that you have installed Python and Pip, you can use Pip to install Django. Run the following command.</span>
<pre><code class="language-bash">sudo pip3 install django</code></pre>
<span style="font-weight: 400;">This will install the latest version of Django on your system.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Verify the Django installation</span></li>
</ul>
<span style="font-weight: 400;">To verify that Django has been installed correctly run the following command.</span>
<pre><code class="language-bash">django-admin --version</code></pre>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Clone the Horilla repository</span></li>
</ul>
<span style="font-weight: 400;">Open your terminal and navigate to the directory where you want to clone the Horilla repository. Once you are in the desired directory, run the following command:</span>
<pre><code class="language-bash">git clone https://github.com/horilla-opensource/horilla.git</code></pre>
<span style="font-weight: 400;">This will clone the Horilla repository to your system.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Install the required Python packages</span></li>
</ul>
<span style="font-weight: 400;">Navigate to the Horilla directory using the following command:</span>
<pre><code class="language-bash">cd horilla</code></pre>
<span style="font-weight: 400;">Once you are inside the Horilla project directory, install the required Python packages using the following command:</span>
<pre><code class="language-bash">pip install -r requirements.txt</code></pre>
<span style="font-weight: 400;">This command will install all the necessary Python packages required by the Horilla application.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Setup the database</span></li>
</ul>
<span style="font-weight: 400;">Now that you have installed the required packages, it's time to set up the database. Run the following commands to create the necessary tables:</span>
<pre><code class="language-bash">python3 manage.py makemigrations
python3 manage.py migrate</code></pre>
<span style="font-weight: 400;">This will create the required tables in your database.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Create the admin employee user</span></li>
</ul>
<span style="font-weight: 400;">Next, you need to create an admin user for the Horilla application. Run the following command to create an admin user:</span>
<pre><code class="language-bash">python3 manage.py createhorillaauser</code></pre>
<span style="font-weight: 400;">This will create the required tables in your database.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Create the admin employee user</span></li>
</ul>
<span style="font-weight: 400;">Next, you need to create an admin user for the Horilla application. Run the following command to create an admin user:</span>
<pre><code class="language-bash">python3 manage.py createhorillaauser</code></pre>
<span style="font-weight: 400;">Follow the prompts to enter the details for the admin user.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Run the Horilla application</span></li>
</ul>
<span style="font-weight: 400;">Now that you have completed all the necessary steps, you can run the Horilla application. To start the Horilla application, run the following command:</span>
<pre><code class="language-bash">python3 manage.py runserver</code></pre>
<span style="font-weight: 400;">This will start the Horilla application on your local server. You can access the application by opening your web browser and navigating to http://localhost:8000/. </span>

<span style="font-weight: 400;">Congratulations! You have successfully installed and set up Horilla on your system.</span>

&nbsp;
<blockquote><span style="font-weight: 400;">By default an SQLite3 database will be created. If you wish to change the database to any other, use this reference.</span></blockquote>
<h2></h2>
<h2 id="macos">macOS</h2>
<span style="font-weight: 400;">Before installing Django and Horilla in your system, make sure that you have python installed on your system.</span>

<span style="font-weight: 400;">You can download the latest version of Python from the official website : </span>

<a href="https://www.python.org/downloads/macos/"><span style="font-weight: 400;">https://www.python.org/downloads/macos/</span></a>

<span style="font-weight: 400;">After python is installed, lets proceed with the installation of Django.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Install Django</span></li>
</ul>
<span style="font-weight: 400;">Use the Pip command to install Django to your system. Open the terminal and run the following command.</span>
<pre><code class="language-bash">pip install Django</code></pre>
<span style="font-weight: 400;">This will install the latest version of python of Django to your macOS system.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Verify the installation</span></li>
</ul>
<span style="font-weight: 400;">After the installation is complete, you can verify the installation using the command in your terminal</span>
<pre><code class="language-bash">django-admin --version</code></pre>
<span style="font-weight: 400;">This shows the version number of Django installed, if its installed successfully.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Clone the Horilla repository</span></li>
</ul>
<span style="font-weight: 400;">Open your terminal and navigate to the directory where you want to clone the Horilla repository. Once you are in the desired directory, run the following command:</span>
<pre><code class="language-bash">git clone https://github.com/horilla-opensource/horilla.git</code></pre>
&nbsp;

<span style="font-weight: 400;">This will clone the Horilla repository to your system.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Install the required Python packages</span></li>
</ul>
<span style="font-weight: 400;">Navigate to the Horilla directory using the following command:</span>
<pre><code class="language-bash">cd horilla</code></pre>
<span style="font-weight: 400;">Once you are inside the Horilla project directory, install the required Python packages using the following command:</span>
<pre><code class="language-bash">pip install -r requirements.txt</code></pre>
<span style="font-weight: 400;">This command will install all the necessary Python packages required by the Horilla application.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Setup the database</span></li>
</ul>
<span style="font-weight: 400;">Now that you have installed the required packages, it's time to set up the database. Run the following commands to create the necessary tables:</span>
<pre><code class="language-bash">python3 manage.py makemigrations
python3 manage.py migrate</code></pre>
This will create the required tables in your database.
<ul>
 	<li>Create the admin employee user
Next, you need to create an admin user for the Horilla application. Run the following command to create an admin user:</li>
</ul>
<pre><code class="language-bash">python3 manage.py createhorillauser</code></pre>
<span style="font-weight: 400;">Follow the prompts to enter the details for the admin user.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Run the Horilla application</span></li>
</ul>
<span style="font-weight: 400;">Now that you have completed all the necessary steps, you can run the Horilla application. To start the Horilla application, run the following command:</span>
<pre><code class="language-bash">python3 manage.py runserver</code></pre>
&nbsp;

<span style="font-weight: 400;">This will start the Horilla application on your local server. You can access the application by opening your web browser and navigating to http://localhost:8000/. </span>

<span style="font-weight: 400;">Congratulations! You have successfully installed and set up Horilla on your system.</span>