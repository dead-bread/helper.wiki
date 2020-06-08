```HTML
<div class="container">
    <div class="row">
        <div class="col-md-8">
            <form method="POST" name="add" id="add">
                <div class="form-group row">
                    <label for="title" class="col-4 col-form-label">Titel</label>
                    <div class="col-8">
                        <input id="title" name="title" placeholder="Titel" type="text" class="form-control">
                    </div>
                </div>
                <div class="form-group row">
                    <label for="body" class="col-4 col-form-label">Inhalt</label>
                    <div class="col-8">
                        <textarea id="body" name="body" cols="40" rows="5" class="form-control"></textarea>
                    </div>
                </div>
                <div class="form-group row">
                    <div class="offset-4 col-8">
                        <button name="submit" type="submit" class="btn btn-primary">Beitrag anlegen</button>
                    </div>
                </div>
            </form>
        </div>
    </div>
</div>```