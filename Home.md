Welcome to the bootstrap4-website wiki!

The following are the steps to create a simple single page business web page using Bootstrap 4.

1. Use the below starter template available on the Bootstrap 4 website. [Starter template](https://getbootstrap.com/docs/4.1/getting-started/introduction/). Create index.html with the below code.

```html
<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css" integrity="sha384-MCw98/SFnGE8fJT3GXwEOngsV7Zt27NXFoaoApmYm81iuXoPkFOJwJ8ERdknLPMO" crossorigin="anonymous">

    <title>Hello, world!</title>
  </head>
  <body>
    <h1>Hello, world!</h1>

    <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.3/umd/popper.min.js" integrity="sha384-ZMP7rVo3mIykV+2+9J3UJ46jBk0WLaUAdn689aCwoqbBJiSnjAK/l8WvCWPIPm49" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/js/bootstrap.min.js" integrity="sha384-ChfqqxuZUCnJSK3+MXmPNIyE6ZbWh2IMqE241rYiqJxyMiZ6OW/JmZQ5stwEULTy" crossorigin="anonymous"></script>
  </body>
</html>
```

2. Change `shrink-to-fit=no">` to `shrink-to-fit=yes">`. Change the title to `Home Page`.  
3. Remove `<h1>Hello, world!</h1>` and add a navigation bar which contains links to various sections of the page. 
```
<header id="home">
    <!-- Fixed navbar -->
      <nav class="navbar navbar-expand-md navbar-dark fixed-top nav-bgcolor">
        <a class="navbar-brand" href="#">Anvean Technologies</a>
        <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarCollapse" aria-controls="navbarCollapse" aria-expanded="false" aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarCollapse">
          <ul class="navbar-nav mr-auto">
            <li class="nav-item active">
              <a class="nav-link" href="#">Home <span class="sr-only">(current)</span></a>
            </li>
			<li class="nav-item dropdown">
            <a class="nav-link dropdown-toggle" href="http://example.com" id="dropdown01" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">Products</a>
            <div class="dropdown-menu" aria-labelledby="dropdown01">
              <a class="dropdown-item" href="#">Product 1</a>
              <a class="dropdown-item" href="#">Product 2</a>
              <a class="dropdown-item" href="#">Product 3</a>
            </div>
          </li>
			<li class="nav-item">
              <a class="nav-link" href="#services">Services </a>
            </li>
			<li class="nav-item">
              <a class="nav-link" href="#about">About Us </a>
            </li>
			<li class="nav-item">
              <a class="nav-link" href="#contact">Contact Us </a>
            </li>
            
          </ul>
          <form class="form-inline mt-2 mt-md-0">
            <input class="form-control mr-sm-2" type="text" placeholder="Search" aria-label="Search">
            <button class="btn btn-secondary my-2 my-sm-0" type="submit">Search</button>
          </form>
        </div>
      </nav>
    </header>
``` 

4. Add a jumbotron section below the navigation bar. 
```
<!-- Begin page content -->
	 <main role="main">

      <!-- Main jumbotron for a primary marketing message or call to action -->
      <div class="jumbotron jumbo-bgcolor text-light">
        <div class="container">
          <h1 class="display-3">Anvean Technologies!</h1>
          <p>Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui.</p>
          <p><a class="btn btn-primary btn-lg" href="#" role="button">Learn more &raquo;</a></p>
        </div>
      </div>
```
5. Add different sections to the page.
```
	  <div id="products" class="container-fluid">
          <div class="container">
            <h2>Products</h2>
            <p>Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui. </p>
            <p><a class="btn btn-secondary" href="#" role="button">View details &raquo;</a></p>
          
          </div>
       </div> <!-- /container-fluid -->

	 <div id="services" class="container-fluid alter-section-color">
          <div class="container">
            <h2>Services</h2>
            <p>Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui. </p>
            <p><a class="btn btn-secondary" href="#" role="button">View details &raquo;</a></p>
          </div>
      </div> <!-- /container-fluid -->

<div id="about" class="container-fluid">
        <div class="container">
            <h2>About Us</h2>
            <p>Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui. </p>
            <p><a class="btn btn-secondary" href="#" role="button">View details &raquo;</a></p>
          </div>
      </div> <!-- /container-fluid -->
	  
    <div id="contact" class="container-fluid alter-section-color">
        
		  <div class="container">
            <h2>Contact Us</h2>
            <p>Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui. </p>
            <p><a class="btn btn-secondary" href="#" role="button">View details &raquo;</a></p>
         </div>
      </div> <!-- /container-fluid -->
    </main>
```

6. Add a footer section.

```
<footer class="footer paddTop bg-light">
	
	   <div class="container">
	  <div class="row">
	  
		<div class="col-md-6">
        <p>&copy; 2017-<span id="toYear"></span>
		
		<script> toYear = document.getElementById("toYear");
toYear.innerHTML = (new Date()).getFullYear(); </script> Anvean Technologies Pvt. Ltd. 
		All rights reserved.
		</div>
		<div class="col-md-6">
        <p class="float-right"><a href="#home">Back to top</a></p>
		</div>
		</div>
		<div class="row">
	  <div class="col-md-12">
		<div class="footer-legal-links">
			<p><a class="footer-legal-link" href="#">Privacy Policy</a>
			<a class="footer-legal-link" href="#">Terms of Service</a>
			<a class="footer-legal-link" href="#">Site Map</a></p>
		</div>
		</div>
		</div>
		</div>
      </footer>
```

7. Create main.css which contains a few styles and colors under css directory.
```
.nav-bgcolor {
background-color: #4db3e9;
}

.jumbo-bgcolor {
background-color: #2b73b3;
}

.container {
	padding-top:10px;
	padding-bottom:10px;
}

.alter-section-color {
background-color: #eee;
}
``` 
8. Add main.css link to index.html.
```
<link href="./css/main.css" rel="stylesheet">
```

Feel free to change the css file to change the style and color of the page to suite your need.