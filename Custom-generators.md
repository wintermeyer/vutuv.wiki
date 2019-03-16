We are using custom templates for context and schema generation, using the Phoenix generators.
This wiki page is a guide to how to use the generators with these templates.

For more information about the Phoenix generators, see the documentation for
[phx.gen.context](https://hexdocs.pm/phoenix/Mix.Tasks.Phx.Gen.Context.html) and
[phx.gen.schema](https://hexdocs.pm/phoenix/Mix.Tasks.Phx.Gen.Schema.html).

## Overview

The custom templates add typespecs to the context and schema modules, and they also replace
the 'bang' get functions with get functions that return nil instead of raising.

After running the generator, you will need to make some small edits to the generated files.
The main change is to update the schema module type, replacing `any` with the correct type.

## Example

This example uses the following shell command, which you need to run in the root directory of the project,
to generate a `Socials` context module and a `posts` table.

```bash
mix phx.gen.context Socials Post posts body title page_info_cache visibility_level published_at:utc_datetime user_id:references:users
```

In this command, Socials is the name of the context module, Post is the name of the schema module,
posts is the name of the database table, and the other arguments are database fields (the type of each field
is string by default).

After running the above command, you will need to edit the generated files
(this example involves more editing because we have added the user association).

In the Vutuv.Socials module (lib/vutuv/socials.ex), change:

```elixir
  alias Vutuv.Repo

  @type changeset_error :: {:error, Ecto.Changeset.t()}

  alias Vutuv.Socials.Post
```

to:

```elixir
  alias Vutuv.{Repo, Socials.Post}

  @type changeset_error :: {:error, Ecto.Changeset.t()}
```

In the Vutuv.Socials.Post module (lib/vutuv/socials/post.ex), change:

```elixir
  @type t :: %__MODULE__{
    id: integer,
    body: any,
    page_info_cache: any,
    published_at: any,
    title: any,
    visibility_level: any,
    inserted_at: DateTime.t(),
    updated_at: DateTime.t()
  }
```

to (changing `any` to the correct type and adding the user_id and user lines):

```elixir
  @type t :: %__MODULE__{
    id: integer,
    body: String.t(),
    page_info_cache: String.t(),
    published_at: DateTime.t(),
    title: String.t(),
    visibility_level: String.t(),
    user_id: integer,
    user: User.t() | %Ecto.Association.NotLoaded{},
    inserted_at: DateTime.t(),
    updated_at: DateTime.t()
  }
```

Also, replace `field :user_id, :id` with `belongs_to :user, User` in the schema function.

Then run `mix format` and `mix test`.

In this case, because we have added the user association, we need to make further edits to the
`lib/vutuv/socials.ex` and `test/vutuv/socials/socials_test.exs` files.
