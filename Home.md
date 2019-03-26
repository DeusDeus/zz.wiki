
@model Crud.Models.Clientes
@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.0/js/bootstrap.min.js"></script>
<section class="content">
    <div class="box box-solid">
        <div class="box-body table-responsive no-padding">
            <div>
                
               <h1>Crud</h1> 
            </div>
           

            <button type="button" class="btn btn-info btn-lg" data-toggle="modal" data-target="#myModal">Open Modal</button>

            <!-- Modal -->
            <div id="myModal" class="modal fade" role="dialog">
                <div class="modal-dialog">

                    <!-- Modal content-->
                    <div class="modal-content">
                        <div class="modal-header">
                            <button type="button" class="close" data-dismiss="modal">&times;</button>
                            <h4 class="modal-title">Modal Header</h4>
                        </div>
                        <div class="modal-body">
                            @Html.Action("Crear")
                        </div>
                        <div class="modal-footer">
                            <button type="button" class="btn btn-default" data-dismiss="modal">Close</button>
                        </div>
                    </div>

                </div>
            </div>


            <input class="form-control" id="myInput" type="text" placeholder="Search..">
            <table  class="table table-hover">
                <thead>

                    <tr>
                        <th>
                            @Html.DisplayNameFor(model => model.Nombre)
                        </th>
                        <th>
                            @Html.DisplayNameFor(model => model.RFC)
                        </th>
                        <th>
                            @Html.DisplayNameFor(model => model.TipoPersonaSat)
                        </th>
                        <th>
                            @Html.DisplayNameFor(model => model.ContactoCliente_ContactoId)
                        </th>
                        <th>
                            @Html.DisplayNameFor(model => model.TipoClienteId)
                        </th>
                    </tr>
                </thead>
                <tbody id="myTable">
                    @foreach (var item in ViewBag.lista)
                    {


                        <tr>
                            <td>
                                @item.nombre
                            </td>
                            <td>
                                
                            </td>
                            <td>
                              
                            </td>
                            <td>
                               
                            </td>
                            <td>
                                
                            </td>
                            <td>
                                @Html.ActionLink("Edit", "Edit", new { id = item.ClienteId }) |
                                @Html.ActionLink("Details", "Details", new { id = item.ClienteId }) |
                                @Html.ActionLink("Delete", "Delete", new { id = item.ClienteId })
                            </td>
                        </tr>      
                    }
                </tbody>
            </table>
            <br />
        </div>
    </div>
</section>
      <script>
$(document).ready(function(){
  $("#myInput").on("keyup", function() {
    var value = $(this).val().toLowerCase();
    $("#myTable tr").filter(function() {
      $(this).toggle($(this).text().toLowerCase().indexOf(value) > -1)
    });
  });
});
</script>


