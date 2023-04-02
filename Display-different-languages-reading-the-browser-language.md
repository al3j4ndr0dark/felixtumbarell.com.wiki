<!DOCTYPE html>
<html>
<head>
	<title>Felix Tumbarell</title>
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	
</head>


<style>

#element1{
    color: black;
}


</style>


<body>
	

	<header>
	


	</header>

	<!-- Here is PAGE 2	 -->

	<a id="minombre"> Hola</a>
						


<!-- L afuncion qu ecambia las letras -->


		<script>
	
   
             let language = navigator.language;
				let dashIndex = language.indexOf('-');
				if (dashIndex >= 0) {
					language = language.substring(0, dashIndex);
				}


                switch (language) {
                case 'es' :
                document.getElementById("minombre").innerText =  "Mi nombre es Felix ";
                break; 
				case 'en':
                document.getElementById("minombre").innerText =  "My Name is Felix "; 
				break; 
				case 'ru':
                document.getElementById("minombre").innerText =  "Я Felix "; 
				break; 
				case 'de':
                document.getElementById("minombre").innerText =  "Mein Name ist Felix "; 
				break; 
				case 'zh':
                document.getElementById("minombre").innerText =  "我的名字是菲利克斯";             
                }





		</script>









	
</body>
</html>
