<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>max</title>
</head>
<body>
	<script type="text/javascript">
		function getMax(x,y){
			var max;
			x > y ? max=x : max=y;
			return max;
		}
		var x = Math.random();
		var y = Math.random();		
		var maxer = getMax(x,y);
		document.write('x='+ x +'<br/>'+'y=' + y+'<br/>'+'max=' + maxer)
	</script>
</body>
</html>
