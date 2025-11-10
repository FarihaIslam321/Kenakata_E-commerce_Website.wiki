
  <h1>🏗️ MVT ARCHITECTURE</h1>

<p> Django follows the <strong> MVT (Model-View-Template) architectural pattern</strong> , which is a variation of the traditional MVC (Model-View-Controller) design pattern used in web development.This pattern separates the application into three main components:</p>

<h2> 1. Model </h2>
<strong> Model </strong> acts as the data layer of an application. It defines the structure of the database and handles data-related logic</p>
<ul>
	<li>Models typically represent database tables.
	<li>Responsible for querying, inserting, updating, and deleting data.
	<li>Usually backed by relational databases such as MySQL, PostgreSQL, or SQLite.
</ul>
<h2> 2. View </h2>
<strong> View </strong> handles business logic and user interface rendering. It processes user requests and prepares data for display.
<ul>
	<li>Interacts with models to fetch or update data.
	<li>Passes data to templates for rendering.
         <li>In Django, views are implemented as Python functions or classes that return HTTP responses.
</ul>
<h2>3. Template</h2>
<strong>Template</strong> is responsible for presenting data to the user. It combines static content with dynamic data using template syntax.
<ul>
            <li>Contains HTML, CSS, and JavaScript for the user interface.
             <li>Uses Django Template Language (DTL) to insert dynamic data.
	      <li>Displays data passed from views in a structured format.
</ul>


<h2>🔗 Detailed MVT Document</h2>
<p><strong >For the complete Model-View-Template (MVT) architecture file, visit the link below:</strong></p>
<p><a href="https://github.com/FarihaIslam321/Kenakata_E-commerce_Website/blob/main/information/MVT_architecture_pattern.pdf" target="_blank"><strong>📄 View Full MVT Document on GitHub</strong></a></p>
