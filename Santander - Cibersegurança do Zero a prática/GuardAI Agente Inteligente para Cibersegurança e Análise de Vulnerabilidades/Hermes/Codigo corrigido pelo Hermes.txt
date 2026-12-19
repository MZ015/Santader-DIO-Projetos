import sqlite3


def fazer_login(usuario, senha):
    try:
        conexao = sqlite3.connect("banco_de_dados.db")
        try:
            resultado = conexao.execute(
                "SELECT 1 FROM usuarios WHERE username = ? AND password = ? LIMIT 1",
                (usuario, senha),
            ).fetchone()
        finally:
            conexao.close()
    except sqlite3.Error:
        # Não exponha detalhes internos do banco para quem tenta se autenticar.
        return "Não foi possível validar o acesso."

    if resultado:
        return "Acesso Permitido!"
    return "Acesso Negado."