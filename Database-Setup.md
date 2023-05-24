<h1>Database Setup</h1>
<span style="font-weight: 400;">By default an SQLite database will be set up for the project, in case you wish to change the database of your choice, please use the below reference to do the same.</span>

<iframe title="YouTube video player" src="https://www.youtube.com/embed/VA9S5bib4TU" width="560" height="315" frameborder="0" allowfullscreen="allowfullscreen"></iframe>
<h2 id="postgressql"><b>Postgresql</b></h2>
<span style="font-weight: 400;">To set up a postgresql database for the project, first you have to install the PostgreSQL and its python package psycopg2 .</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Install the psycopg2 package using pip. This package is a PostgreSQL database adapter for Python.</span></li>
</ul>
<pre><code class="language-bash">pip install psycopg2</code></pre>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">In the project settings file (horilla/settings.py), add the following database settings:</span></li>
</ul>
<pre><code class="language-python">DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': '',
        'USER': '',
        'PASSWORD': '',
        'HOST': '',
        'PORT': '',
    }
}
</code></pre>
<span style="font-weight: 400;">Replace </span><i><span style="font-weight: 400;">&lt;database_name&gt;, &lt;database_user&gt;, &lt;database_password&gt;, &lt;database_host&gt;, and &lt;database_port&gt;</span></i><span style="font-weight: 400;"> with your PostgreSQL database settings.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Run migrations to create the necessary database tables.</span></li>
</ul>
<pre><code class="language-bash">
python manage.py makemigrations
python manage.py migrate
</code></pre>
<span style="font-weight: 400;">For more details: </span><a href="https://docs.djangoproject.com/en/4.2/ref/databases/#postgresql-notes"><span style="font-weight: 400;">Django PostgreSQL Database</span></a>
<h2 id="mySQL"><b>MySQL</b></h2>
<span style="font-weight: 400;">To configure a MySQL database in Django, follow these steps:</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Install the mysqlclient package which will allow Django to interact with MySQL. You can install it using pip</span></li>
</ul>
<pre><code class="language-bash">
pip install mysqlclient
</code></pre>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">In the project settings file (horilla/settings.py), add the following database settings:</span></li>
</ul>
<pre><code class="language-python">
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': '',
        'USER': '',
        'PASSWORD': '',
        'HOST': '',
        'PORT': '',
    }
}
</code></pre>
<span style="font-weight: 400;">Replace </span><i><span style="font-weight: 400;">&lt;database_name&gt;, &lt;database_user&gt;, &lt;database_password&gt;, &lt;database_host&gt;, and &lt;database_port&gt; </span></i><span style="font-weight: 400;">with your MySQL database settings. </span>
<ul>
 	<li><span style="font-weight: 400;">Run migrations to create the necessary database tables.</span></li>
</ul>
<pre><code class="language-bash">
python manage.py makemigrations
python manage.py migrate
</code></pre>
<span style="font-weight: 400;">For more details: </span><a href="https://docs.djangoproject.com/en/4.2/ref/databases/#mysql-notes"><span style="font-weight: 400;">Django MySQL Database</span></a>
<h2 id="MariaDB"><b>MariaDB</b></h2>
<span style="font-weight: 400;">To configure a MariaDB database with Django, you can follow the same steps used for MySQL database configuration as shown above. </span>

<span style="font-weight: 400;">For more details: </span><a href="https://docs.djangoproject.com/en/4.2/ref/databases/#mariadb-notes"><span style="font-weight: 400;">Django MariaDB Database</span></a>
<h2><b>SQLite</b></h2>
<span style="font-weight: 400;">To configure a SQLite database with Django, you can follow these steps:</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">In the project settings file (settings.py), add the following database settings:</span></li>
</ul>
<pre><code class="language-python">
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
</code></pre>
<i><span style="font-weight: 400;">This will create a SQLite database in your project directory named db.sqlite3.</span></i>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Run migrations to create the necessary database tables.</span></li>
</ul>
<pre><code class="language-python">
python manage.py makemigrations
python manage.py migrate
</code></pre>
<i><span style="font-weight: 400;">Note that SQLite has some limitations compared to other databases, so you may need to consider these limitations if you have a large amount of data or a high level of concurrency in your application.</span></i>

<span style="font-weight: 400;">For more details: </span><a href="https://docs.djangoproject.com/en/4.2/ref/databases/#sqlite-notes"><span style="font-weight: 400;">Django SQLite Database</span></a>
<h2 id="oracleDB"><b>OracleDB</b></h2>
<span style="font-weight: 400;">To configure an Oracle database with Django, you can follow these steps:</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Install the cx_Oracle package which will allow Django to interact with Oracle. You can install it using pip:</span></li>
</ul>
<span style="font-weight: 400;">Pip install cx_Oracle</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">In the project settings file (settings.py), add the following database settings:</span></li>
</ul>
<pre><code class="language-python">
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.oracle',
        'NAME': '',
        'USER': '',
        'PASSWORD': '',
        'HOST': '',
        'PORT': '',
    }
}
</code></pre>
Replace <i><span style="font-weight: 400;">&lt;database_name&gt;, &lt;database_user&gt;, &lt;database_password&gt;, &lt;database_host&gt;, and &lt;database_port&gt;</span></i> with the appropriate values for your Oracle installation.
Run migrations to create the necessary database tables
<pre><code class="language-python">python manage.py makemigrations
python manage.py migrate
</code></pre>
<span style="font-weight: 400;">For more details: </span><a href="https://docs.djangoproject.com/en/4.2/ref/databases/#oracle-notes"><span style="font-weight: 400;">Django Oracle Database</span></a>

&nbsp;

<span style="font-weight: 400;">Replace </span><i><span style="font-weight: 400;">&lt;database_name&gt;, &lt;database_user&gt;, &lt;database_password&gt;, &lt;database_host&gt;, and &lt;database_port&gt;</span></i><span style="font-weight: 400;"> with the appropriate values for your Oracle installation.</span>
<ul>
 	<li style="font-weight: 400;" aria-level="1"><span style="font-weight: 400;">Run migrations to create the necessary database tables.</span></li>
</ul>
<pre><code class="language-bash">
python manage.py makemigrations
python manage.py migrate
</code></pre>
Note that Oracle has some specific requirements for its database setup, so you may need to consult Oracle's documentation for more information on how to set up your database correctly.

<span style="font-weight: 400;">For more details: </span><a href="https://docs.djangoproject.com/en/4.2/ref/databases/#oracle-notes"><span style="font-weight: 400;">Django Oracle Database</span></a>