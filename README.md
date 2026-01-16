# indice-de-masa-corporal-luis-enrique
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Sistema IMC</title>
<style>
    body {
        font-family: 'Arial', sans-serif;
        max-width: 1200px;
        margin: 0 auto;
        padding: 20px;
        background-color: #0a0a0a;
        color: #ffffff;
    }
    .container {
        background-color: rgba(0, 0, 0, 0.8);
        padding: 30px;
        border-radius: 12px;
        border: 2px solid #ff0033;
        box-shadow: 0 0 20px #ff0033, 0 0 40px rgba(255, 0, 51, 0.3);
    }
    .form {
        margin-bottom: 30px;
        padding: 20px;
        border: 1px solid #ff0033;
        border-radius: 8px;
        background: rgba(255, 255, 255, 0.05);
    }
    .form_label {
        display: block;
        margin-top: 15px;
        font-weight: bold;
        color: #ffffff;
        text-shadow: 0 0 10px #ff0033;
    }
    .form_input {
        width: 100%;
        padding: 12px;
        margin-top: 8px;
        border: 1px solid #ff0033;
        border-radius: 6px;
        box-sizing: border-box;
        background-color: rgba(255, 255, 255, 0.1);
        color: #ffffff;
        font-size: 16px;
        transition: all 0.3s ease;
    }
    .form_input:focus {
        outline: none;
        border-color: #ffffff;
        box-shadow: 0 0 15px #ff0033, 0 0 25px rgba(255, 0, 51, 0.5);
        background-color: rgba(255, 255, 255, 0.15);
    }
    button {
        margin-top: 20px;
        padding: 12px 25px;
        background: linear-gradient(45deg, #ff0033, #ff3366);
        color: white;
        border: none;
        border-radius: 6px;
        cursor: pointer;
        margin-right: 15px;
        font-weight: bold;
        text-transform: uppercase;
        letter-spacing: 1px;
        transition: all 0.3s ease;
        box-shadow: 0 0 15px rgba(255, 0, 51, 0.5);
    }
    button:hover {
        background: linear-gradient(45deg, #ff3366, #ff0033);
        box-shadow: 0 0 20px #ff0033, 0 0 30px rgba(255, 0, 51, 0.7);
        transform: translateY(-2px);
    }
    h1 {
        color: #ffffff;
        text-align: center;
        text-shadow: 0 0 15px #ff0033, 0 0 25px rgba(255, 0, 51, 0.8);
        border-bottom: 2px solid #ff0033;
        padding-bottom: 15px;
        margin-bottom: 30px;
        font-size: 2.5em;
    }
    table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 20px;
        border: 1px solid #ff0033;
        box-shadow: 0 0 20px rgba(255, 0, 51, 0.3);
    }
    th, td {
        border: 1px solid #ff0033;
        padding: 15px;
        text-align: left;
        background-color: rgba(255, 255, 255, 0.05);
    }
    th {
        background: linear-gradient(45deg, #ff0033, #ff3366);
        color: white;
        font-weight: bold;
        text-transform: uppercase;
        letter-spacing: 1px;
        text-shadow: 0 0 10px rgba(0, 0, 0, 0.5);
    }
    tr:nth-child(even) {
        background-color: rgba(255, 255, 255, 0.02);
    }
    tr:hover {
        background-color: rgba(255, 0, 51, 0.1);
        box-shadow: inset 0 0 10px rgba(255, 0, 51, 0.3);
    }
    .imc-low { 
        background-color: rgba(255, 235, 59, 0.2); 
        color: #ffeb3b;
        text-shadow: 0 0 10px #ffeb3b;
    }
    .imc-normal { 
        background-color: rgba(139, 195, 74, 0.2); 
        color: #8bc34a;
        text-shadow: 0 0 10px #8bc34a;
    }
    .imc-overweight { 
        background-color: rgba(255, 152, 0, 0.2); 
        color: #ff9800;
        text-shadow: 0 0 10px #ff9800;
    }
    .imc-obesity { 
        background-color: rgba(255, 0, 51, 0.3); 
        color: #ffffff;
        text-shadow: 0 0 10px #ff0033;
        font-weight: bold;
    }
    .btn-modify { 
        background: linear-gradient(45deg, #2196F3, #21CBF3);
        box-shadow: 0 0 10px rgba(33, 150, 243, 0.5);
    }
    .btn-delete { 
        background: linear-gradient(45deg, #ff0033, #ff3366);
        box-shadow: 0 0 10px rgba(255, 0, 51, 0.5);
    }
    .btn-back { 
        background: linear-gradient(45deg, #607D8B, #78909C);
        box-shadow: 0 0 10px rgba(96, 125, 139, 0.5);
    }
    .actions a {
        padding: 8px 15px;
        color: white;
        text-decoration: none;
        border-radius: 4px;
        margin-right: 8px;
        display: inline-block;
        font-size: 14px;
        transition: all 0.3s ease;
    }
    .actions a:hover {
        transform: translateY(-2px);
        box-shadow: 0 0 15px currentColor;
    }
    .footer {
        margin-top: 30px;
        text-align: center;
    }
    .alert {
        padding: 20px;
        margin-bottom: 25px;
        border: 1px solid transparent;
        border-radius: 8px;
        text-align: center;
        font-weight: bold;
        text-shadow: 0 0 10px currentColor;
    }
    .alert-success {
        color: #8bc34a;
        background-color: rgba(139, 195, 74, 0.1);
        border-color: #8bc34a;
        box-shadow: 0 0 15px rgba(139, 195, 74, 0.3);
    }
    .alert-error {
        color: #ff0033;
        background-color: rgba(255, 0, 51, 0.1);
        border-color: #ff0033;
        box-shadow: 0 0 15px rgba(255, 0, 51, 0.3);
    }
    .table-container {
        border-radius: 8px;
        overflow: hidden;
        border: 1px solid #ff0033;
        box-shadow: 0 0 25px rgba(255, 0, 51, 0.4);
    }
    input::placeholder {
        color: rgba(255, 255, 255, 0.5);
    }
</style>
</head>
<body>
    <div class="container">
        <?php
        $conexion = mysqli_connect("localhost", "root", "", "indicemasa");
        if (!$conexion) {
            echo "<div class='alert alert-error'>Error al conectarse a la base de datos</div>";
        }
        $action = isset($_GET['action']) ? $_GET['action'] : '';
        if ($action == '' || $action == 'form') {
            echo '
            <form action="?action=save" method="POST" class="form">
                <h1>Datos de la persona</h1>
                <label class="form_label">Id</label>
                <input class="form_input" type="text" name="id" required>
                <label class="form_label">Nombre</label>
                <input class="form_input" type="text" name="nombre" required>
                <label class="form_label">Peso (kg)</label>
                <input class="form_input" type="number" step="0.01" name="peso" required>
                <label class="form_label">Altura (m)</label>
                <input class="form_input" type="number" step="0.01" name="altura" required>
                <button type="submit">GUARDAR</button>
                <button type="button" onclick="window.location.href=\'?action=show\'">MOSTRAR DATOS</button>
            </form>';
        }
        elseif ($action == 'save' && $_SERVER["REQUEST_METHOD"] == "POST") {
            $id = mysqli_real_escape_string($conexion, $_POST['id']);
            $nombre = mysqli_real_escape_string($conexion, $_POST['nombre']);
            $peso = mysqli_real_escape_string($conexion, $_POST['peso']);
            $altura = mysqli_real_escape_string($conexion, $_POST['altura']);

            $data = "INSERT INTO imc(id, nombre, peso, altura) 
                      VALUES ('$id', '$nombre', '$peso', '$altura')";
            $ejecutar = mysqli_query($conexion, $data);

            if ($ejecutar) {
                echo "<div class='alert alert-success'><h2>Datos insertados correctamente</h2></div>";
                echo "<script>alert('Datos guardados correctamente');</script>";
            } else {
                echo "<div class='alert alert-error'><h2>Error: los datos no pudieron guardarse</h2></div>";
                echo "<script>alert('Error al guardar los datos');</script>";
            }
            
            echo '<br><button onclick="window.location.href=\'?action=form\'">Regresar</button>';
        }
        elseif ($action == 'show') {
            echo '<h1>Lista de Personas</h1>';
            
            echo '<div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Id</th>
                            <th>Nombre</th>
                            <th>Peso</th>
                            <th>Altura</th>
                            <th>IMC</th>
                            <th>Estado</th>
                            <th>Consejo</th>
                            <th>Acciones</th>
                        </tr>
                    </thead>
                    <tbody>';
            $sql = "SELECT * FROM imc";
            $resultado = mysqli_query($conexion, $sql);
            if ($resultado && mysqli_num_rows($resultado) > 0) {
                while ($fila = mysqli_fetch_assoc($resultado)) {
                    $peso = $fila['peso'];
                    $altura = $fila['altura'];
                    $imc = $peso / ($altura * $altura);
                    $estado = "";
                    $consejo = "";
                    $imcClass = ""; 
                    if ($imc < 18.5) {
                        $estado = "Bajo peso";
                        $consejo = "Debes aumentar de peso. Consulta a un nutricionista.";
                        $imcClass = "imc-low";
                    } elseif ($imc >= 18.5 && $imc < 25) {
                        $estado = "Peso normal";
                        $consejo = "¡Excelente! Mantén tus hábitos saludables.";
                        $imcClass = "imc-normal";
                    } elseif ($imc >= 25 && $imc < 30) {
                        $estado = "Sobrepeso";
                        $consejo = "Necesitas hacer ejercicio y mejorar tu alimentación.";
                        $imcClass = "imc-overweight";
                    } else {
                        $estado = "Obesidad";
                        $consejo = "Consulta a un médico y nutricionista urgentemente.";
                        $imcClass = "imc-obesity";
                    }
                    echo "<tr>";
                    echo "<td>".$fila['id']."</td>";
                    echo "<td>".$fila['nombre']."</td>";
                    echo "<td>".$fila['peso']." kg</td>";
                    echo "<td>".$fila['altura']." m</td>";
                    echo "<td class='".$imcClass."'>".number_format($imc, 2)."</td>";
                    echo "<td class='".$imcClass."'>".$estado."</td>";
                    echo "<td>".$consejo."</td>";
                    echo "<td>
                            <div class='actions'>
                                <a class='btn-modify' href='?action=modify&id=".$fila['id']."'>Modificar</a>
                                <a class='btn-delete' href='?action=delete&id=".$fila['id']."' onclick=\"return confirm('¿Seguro que deseas eliminar a esta persona?');\">Eliminar</a>
                            </div>
                          </td>";
                    echo "</tr>";
                }
            } else {
                echo "<tr><td colspan='8' style='text-align:center;'>No hay datos registrados</td></tr>";
            }
            
            echo '</tbody>
                </table>
            </div>
            
            <div class="footer">
                <button class="btn-back" onclick="window.location.href=\'?action=form\'">Regresar al Formulario</button>
            </div>';
        }
        elseif ($action == 'modify' && isset($_GET['id'])) {
            $id = $_GET['id'];
            $sql = "SELECT * FROM imc WHERE id='$id'";
            $resultado = mysqli_query($conexion, $sql);
            if ($resultado && mysqli_num_rows($resultado) > 0) {
                $fila = mysqli_fetch_assoc($resultado);
                echo '<h1>Modificar datos</h1>
                <form action="?action=update" method="POST">
                    <input class="form_input" type="hidden" name="id" value="'.$fila['id'].'">
                    <label class="form_label">Nombre:</label>
                    <input class="form_input" type="text" name="nombre" value="'.$fila['nombre'].'" required><br><br>
                    <label class="form_label">Peso (kg):</label>
                    <input class="form_input" type="number" step="0.01" name="peso" value="'.$fila['peso'].'" required><br><br>
                    <label class="form_label">Altura (m):</label>
                    <input class="form_input" type="number" step="0.01" name="altura" value="'.$fila['altura'].'" required><br><br>

                    <button type="submit">Guardar cambios</button>
                    <button type="button" onclick="window.location.href=\'?action=show\'">Cancelar</button>
                </form>';
            } else {
                echo "<div class='alert alert-error'>No se encontró el registro</div>";
                echo '<button onclick="window.location.href=\'?action=show\'">Regresar</button>';
            }
        }
        elseif ($action == 'update' && $_SERVER["REQUEST_METHOD"] == "POST") {
            $id = mysqli_real_escape_string($conexion, $_POST['id']);
            $nombre = mysqli_real_escape_string($conexion, $_POST['nombre']);
            $peso = mysqli_real_escape_string($conexion, $_POST['peso']);
            $altura = mysqli_real_escape_string($conexion, $_POST['altura']);
            $sql = "UPDATE imc 
                    SET nombre='$nombre', peso='$peso', altura='$altura'
                    WHERE id='$id'";
            if (mysqli_query($conexion, $sql)) {
                echo "<script>alert('Datos actualizados correctamente');window.location='?action=show';</script>";
            } else {
                echo "<div class='alert alert-error'>Error al actualizar: " . mysqli_error($conexion) . "</div>";
                echo '<button onclick="window.location.href=\'?action=show\'">Regresar</button>';
            }
        }
        elseif ($action == 'delete' && isset($_GET['id'])) {
            $id = $_GET['id'];
            $sql = "DELETE FROM imc WHERE id='$id'";
            if (mysqli_query($conexion, $sql)) {
                echo "<script>alert('Registro eliminado correctamente');window.location='?action=show';</script>";
            } else {
                echo "<div class='alert alert-error'>Error al eliminar: " . mysqli_error($conexion) . "</div>";
                echo '<button onclick="window.location.href=\'?action=show\'">Regresar</button>';
            }
        }
        if ($conexion) {
            mysqli_close($conexion);
        }
        ?>
    </div>
</body>
</html>
