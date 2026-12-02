# About

This roughly follows the ocaml version of Nintety-Nine Lisp Problems.
Which can be found here [https://ocaml.org/exercises](https://ocaml.org/exercises).

We use [evcxr](https://github.com/evcxr/evcxr) to run Rust in a Jupypter notebook.

		rustup component add rust-src
		cargo install --locked evcxr_jupyter

Setup Local jupyterlab:

    python -m venv 99rust

    pip install ipykernel jupyterlab jupyterlab-vim jupyterthemes

    source 99rust/bin/activate

Now install Locally:

    mkdir -p "$VIRTUAL_ENV/share/jupyter"

    env JUPYTER_PATH="$VIRTUAL_ENV/share/jupyter" evcxr_jupyter --install
		
Edit the kernel name:

    Open this json: /99rust/share/jupyter/kernels/rust/kernel.json

    Change the display name to: "Rust (99rust)" or whatever you like.

Optionally you can change the python kernel to match the same name.

    python -m ipykernel install --user --name 99rust --display-name "(99rust)"
