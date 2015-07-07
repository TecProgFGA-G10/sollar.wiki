## Descrição das variáveis - Sollar

### Sollar/src/Collision.h

    caixaColisao - /* collision box with an array of 8 x,y,z points*/ - collision_box
    ponto - /* point with information of x,y and z axis */ - point
    posicao - /* position of the point */ - position
    c - /* pointer to collision box */ - box
    pontos - /* points of the shape */ - points
    modelo - /* draws the model*/ - model
    caixa /* pointer to the collision box */ - box_pointer
    max - /* maximum vertex number of the model */ - vertex_max
    vertices - /* vertex of the shape */ - vertex
    numvertices - /* vertex count of a model */ - vertex_count
    maiorX -
    menorX -
    maiorY -
    menorY -
    maiorZ -
    menorZ -
    tmpX - /* temporary variable x */ -
    tmpY - /* temporary variable y */ -
    tmpZ - /* temporary variable z */ -
    item - /* game item */ - game_item
    caixaColisao a - /* first collision box /* - first_collision_box
    caixaColisao b - /* second collision box /* - second_collision_box

### Sollar/src/Explosion.h

    itemDeJogo *explosoes
    NUM_MAX_METEOROS
    explosoes[i].visivel
    explosoes[i].tamanho
    GLMmodel **explosao
    Texture *texturaExplosao, char* filePath
    itemDeJogo *explosoes,
    Texture texturaExplosao,
    GLMmodel *explosao
    MODELO_EXPLOSAO, texturaExplosao, explosao

### Sollar/src/Game.h
    caixaColisao - /* collision box with an array of 8 x,y,z points*/ - collision_box
    GAME_H
    Texture *texturaFundo, char *filePath1, &texturaFundo->texID
    GL_TEXTURE_2D, texturaFundo->texID
    GL_UNSIGNED_BYTE
    GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR
    Texture *texturaGameOver, char* filePath
    texturaGameOver, filePath
    GL_RGBA
    Texture *continuaJogo, char *filePath
    Texture *fimDeJogo, char *filePath
    Texture **texturas
    Texture texturaGameOver
    GL_TEXTURE_2D, texturaGameOver.texID
    GL_QUADS
    MINIMO_X,MAXIMO_Y
    int gameOverSelecionado,
    Texture continuaJogoVerde,
    Texture continuaJogoVermelho
    gameOverSelecionado == CONTINUAR
    int gameOverSelecionado,
    Texture fimJogoVerde,
    Texture fimJogoVermelho
    itemDeJogo *nave,
    GLMmodel **meteoro,
    GLMmodel **explosao,
    GLMmodel **tiro,
    caixaColisao *colisaoMeteoroDefault,
    itemDeJogo *meteoros,
    itemDeJogo *explosoes,
    caixaColisao *colisaoTiroDefault,
    itemDeJogo *tiros

### Sollar/src/Audio_Manager.h

    GERENCIADOR_AUDIO_H
    int audio_rate
    Uint16 amat,
    int audio_channels,
    int audio_buffers
    Mix_Music *musica
    int som,Mix_Chunk *somEfeito
    MODELO_TIRO
    musica
    
### Sollar/src/Display_Manager.h

    GERENCIADOR_GRAFICO_H
    int argc,char **argv
    MODO_GRAFICO
    LARGURA,ALTURA
    NOME_JANELA
    GL_PROJECTION
    GL_MODELVIEW
    0, 0, LARGURA,ALTURA
    GL_DEPTH_TEST
    GL_LESS
    corAmbienteLuz[]
    posicaoLuz[]
    GL_LIGHT0, GL_AMBIENT, corAmbienteLuz
    GL_POSITION, posicaoLuz
    float materialAmbiente[] = {0.2, 0.2, 0.2, 1};
    float materialDifusa[] = {1, 1, 1, 1};
    float materialSpecular[] = {1, 1, 1, 1};
    float brilho = 70;
    int tipo, Texture textura, GLMmodel *modelo
    Texture texturaFundo
    MINIMO_X*5, MAXIMO_Y*5

### Sollar/src/glm.c

    T(x) (model->triangles[(x)])
    GLuint index;
    GLboolean averaged;
    GLfloat a 
    GLfloat b
    GLfloat f
    GLfloat *u, GLfloat *v
    GLfloat* u, GLfloat* v, GLfloat* n
    GLfloat *v
    GLfloat *u, GLfloat *v, GLfloat epsilon
    GLfloat *vectors, GLuint *numvectors, GLfloat epsilon
    GLfloat *copies;
    GLuint copied;
    GLuint i, j
    GLMmodel *model, char *name
    model->nummaterials
    model->materials[i].name, name
    char *path
    char *dir;
    char *filename;
    char buf[128];
    GLuint nummaterials, i;
    GLMmodel *model, char *modelpath, char *mtllibname
    char *dir;
    char *filename;
    GLMmodel *model, FILE *file
    GLuint numvertices;  /* number of vertices in model  */
    GLuint numnormals;   /* number of normals in model   */
    GLuint numtexcoords; /* number of texcoords in model */
    GLuint numtriangles; /* number of triangles in model */
    GLMgroup *group;     /* current group                */
    unsigned v, n, t;
    char buf[128];
    GLuint numvertices;  /* number of vertices in model */
    GLuint numnormals;   /* number of normals in model */
    GLuint numtexcoords; /* number of texcoords in model */
    GLuint numtriangles; /* number of triangles in model */
    GLfloat *vertices;   /* array of vertices */
    GLfloat *normals;    /* array of normals */
    GLfloat *texcoords;  /* array of texture coordinates */
    GLMgroup *group;     /* current group pointer */
    GLuint material;     /* current material             */
    GLuint v, n, t;
    char buf[128];
    GLuint  i;
    GLfloat maxx, minx, maxy, miny, maxz, minz;
    GLfloat cx, cy, cz, w, h, d;
    GLfloat scale;
    GLMmodel *model, GLfloat *dimensions
    GLuint i;
    GLfloat maxx, minx, maxy, miny, maxz, minz;
    GLMmodel *model, GLfloat scale
    GLuint i, swap;
    GLuint  i;
    GLfloat u[3];
    GLfloat v[3];
    int i, w, h, d;
    unsigned char *image;
    char head[70]; /* max line <= 70 in PPM (per spec) */
    GLfloat *vectors;
    GLfloat *copies;
    GLuint numvectors;
    GLuint i;
    GLuint list;
    static GLuint i;
    static GLMgroup *group;
    static GLMtriangle *triangle;
    static GLMmaterial *material;
    GLMgroup *group;
    GLfloat theta, phi, rho, x, y, z, r;
    GLuint i;
    GLMgroup *group;
    GLfloat dimensions[3];
    GLfloat x, y, scalefactor;
    GLuint i;
    GLMnode *node;
    GLMnode *tail;
    GLMnode **members;
    GLfloat *normals;
    GLuint  numnormals;
    GLfloat average[3];
    GLfloat dot, cos_angle;
    GLuint  i, avg;
    GLuint  i;
    GLfloat u[3];
    GLfloat v[3];

### Sollar/src/glm.h

    char *name;           /* name of material    */
    GLfloat diffuse[4];   /* diffuse component   */
    GLfloat ambient[4];   /* ambient component   */
    GLfloat specular[4];  /* specular component  */
    GLfloat emmissive[4]; /* emmissive component */
    GLfloat shininess;    /* specular exponent   */
    define M_PI 3.14159265f
    define GLM_NONE (0)          /* render with only vertices  */
    define GLM_FLAT (1 << 0)     /* render with facet normals  */
    define GLM_SMOOTH (1 << 1)   /* render with vertex normals */
    define GLM_TEXTURE (1 << 2)  /* render with texture coords */
    define GLM_COLOR (1 << 3)      /* render with colors         */
    define GLM_MATERIAL (1 << 4) /* render with materials      */
    GLuint vindices[3]; /* array of triangle vertex indices   */
    GLuint nindices[3]; /* array of triangle normal indices   */
    GLuint tindices[3]; /* array of triangle texcoord indices */
    GLuint findex;
    char *name;              /* name of this group                */
    GLuint numtriangles;     /* number of triangles in this group */
    GLuint *triangles;       /* array of triangle indices         */
    GLuint material;         /* index to material for group       */
    char *pathname;   /* path to this model           */
    char *mtllibname; /* name of the material library */
    GLuint numvertices; /* number of vertices in model */
    GLfloat *vertices;  /* array of vertices           */
    GLuint numnormals; /* number of normals in model */
    GLfloat *normals;  /* array of normals           */
    GLuint numtexcoords; /* number of texcoords in model */
    GLfloat *texcoords;  /* array of texture coordinates */
    GLuint numfacetnorms; /* number of facetnorms in model */
    GLfloat *facetnorms;  /* array of facetnorms           */
    GLuint numtriangles;    /* number of triangles in model */
    GLMtriangle *triangles; /* array of triangles           */
    GLuint nummaterials;    /* number of materials in model */
    GLMmaterial *materials; /* array of materials           */
    GLuint numgroups; /* number of groups in model */
    GLMgroup *groups; /* linked list of groups     */
    GLfloat position[3]; /* position of the model */
    GLMmodel *model, char *filename, GLuint mode
    char *filename, int *width, int *height

### Sollar/src/Game_Ship_Main.c

    caixaColisao - /* collision box with an array of 8 x,y,z points*/ - collision_box
    void desenhaGameOver(void);
    void atualizarEstados(void);
    void trataTeclas(void);
    void teclaEspecial(int , int , int );
    void teclaEspecialSolta(int, int , int );
    void aumentaDificuldade(int );
    void controla(unsigned char , int , int );
    void desenhaHUD();
    void desenha();
    void redimensiona(int , int);
    void timerExplosao(int );
    void timer(int );
    void configura();
    void reconfigura();
    void teclaGameOverEspecial(int, int, int);
    void teclaGameOverNormal(unsigned char , int, int);
    extern void mixaudio(void *unused, Uint8 *stream, int len);
    SDL_AudioSpec fmt;
    itemDeJogo nave;
    /* os modelos do tiro e do aviao sao carregados somente 1 vez, pois, para todos é o mesmo modelo! */
    GLMmodel *meteoro = NULL;
    GLMmodel *tiro = NULL;
    GLMmodel *explosao = NULL;
    /* vetores com os tiros e meteoros e explosoes que podem ser invocados */
    itemDeJogo meteoros[NUM_MAX_METEOROS];
    itemDeJogo tiros[NUM_MAX_TIROS];
    /* é uma explosao por meteoro no máximo */
    itemDeJogo explosoes[NUM_MAX_METEOROS];
    /*caixas de colisao para os meteoros e tiros, quando estao na posicao <0,0,0>
    usadas para recalcular a posicao destas ao enviar um novo objeto */
    caixaColisao colisaoMeteoroDefault;
    caixaColisao colisaoTiroDefault;
    /* texturas */
    Texture texturaAviao;
    Texture texturaMetoro;
    Texture texturaTiro;
    Texture texturaFundo;
    Texture texturaExplosao;
    Texture texturaGameOver;
    Texture continuaJogoVerde;
    Texture continuaJogoVermelho;
    Texture fimJogoVerde;
    Texture fimJogoVermelho;
    /* sinaliza se as teclas foram pressionadas */
    int esquerdaPressionada = FALSE;
    int direitaPressionada = FALSE;
    int cimaPressionada = FALSE;
    int baixoPressionada = FALSE;
    int atirar = FALSE;
    /* número de meteoros para enviar a cada leva */
    int meteorosEnviar;
    /* se está em pause ou não */
    int pausado = FALSE;
    /* os meteoros serão criados neste intervalo de tempo */
    int tempoMeteoro;
    /* número meteoros podem bater na nave */
    int vida;
    /* pontuação */
    unsigned int pontos;
    /* se selecionou continuar ou game over, após perder as vidas */
    int gameOverSelecionado;
    /* música de fundo */
    Mix_Music *musica;
    /* som SFX do tiro */
    Mix_Chunk *somTiro;
    Mix_Chunk *somExplosao;
    /* Frequency of audio playback */
    int audio_rate = 22050;
    /* Format of the audio we're playing */
    Uint16 audio_format = AUDIO_S16;
    /* 2 channels = stereo */
    int audio_channels = 2;
    int audio_buffers = 4096;
    meteorosEnviar = 10;
    tempoMeteoro = 2000;
    pontos = 0;
    vida = 3;
    gameOverSelecionado = CONTINUAR;

### Sollar/src/Meteor.h

    caixaColisao - /* collision box with an array of 8 x,y,z points*/ - collision_box
    define METEORO_H
    GLMmodel **meteoro
    itemDeJogo *meteoros
    itemDeJogo *meteoros,
    int meteorosEnviar,
    caixaColisao colisaoMeteoroDefault
    Texture *texturaMetoro, char *filePath
    caixaColisao *colisaoMeteoroDefault
    NUM_MAX_METEOROS
    itemDeJogo *meteoros,
    Texture texturaMetoro,
    GLMmodel *meteoro

### Sollar/src/Ship.h

    define NAVE_H
    itemDeJogo *nave
    int scala = 0;
    Texture *texturaNave, char* filePath

### Sollar/src/Solar_Utilities.h

    define SOLAR_UTIL_H
    define NUM_MAX_TIROS 10 /* max numbers of shoots */
    define NUM_MAX_METEOROS 20 /* max number of meteors that can appear */
    define FALSE 0
    define TRUE 1
    /* max distance to treat a shoot, on the z axis */
    define MAXIMO_DESENHO_TIRO -30
    /* max distance the meteor moves on z axis, coming to the ship */
    define MAXIMO_DESENHO_METEORO 20
    define Z_INICIAL_METEORO -28 /* initial position of meteors */
    define CAMERA_Z 8 /* camera distance on z axis */
    define VAR_CAMERA 4 /* camera inclination */
    /* to define the field of the game, representing each corner */
    define MINIMO_X -14
    define MAXIMO_X 14
    define MINIMO_Y -14
    define MAXIMO_Y 14
    define AUMENTO_VELOCIDADE_METEORO 0.05 /* meteor's speed variation */
    define ESCALA_AVIAO 2
    define ESCALA_METEORO 1
    define ESCALA_TIRO 1
    define NOVO_METEORO 88 /* send the event to new meteor */
    define DIMINUI_EXPLOSAO 99 /* stop the timer, make the explosion smaller */
    define VALOR_PONTO 10 /* pontuation to be added */
    define MODELO_NAVE 1 /* draw the ship model */
    define MODELO_METEORO 2 /* draw the meteor model */
    define MODELO_TIRO 3 /* draw the shoot model */
    define MODELO_EXPLOSAO 4 /* draw the explosion model */
    define EXPLOSAO_DECRESCIMENTO 0.1 /* will loose 0.1 each time count */
    define GAME_OVER 666 /* game over button selected */
    define CONTINUAR 777 /* continue button selected */
    /* rgba colors and depth test */
    define MODO_GRAFICO  GLUT_DOUBLE | GLUT_RGBA | GLUT_DEPTH
    define LARGURA 800
    define ALTURA 600
    define NOME_JANELA "Sollar"
    float x;
    float y;
    float z;
    GLMmodel *modelo;
    ponto posicao;
    caixaColisao - /* collision box with an array of 8 x,y,z points*/ - collision_box
    colisao;
    ponto posicaoAnterior;
    int visivel;
    float aceleracao;
    float tamanho;
    float rotacao;
    float rotX;
    float rotY;
    float rotZ;
    GLubyte * imageData;
    GLuint  bpp;
    GLuint  width;
    GLuint  height;
    GLuint  texID;
    GLuint  type;
    GLubyte Header[12];
    GLubyte header[6];
    GLuint bytesPerPixel;
    GLuint imageSize;
    GLuint temp;
    GLuint type;
    GLuint Height;
    GLuint Width;
    GLuint Bpp;

### Sollar/src/Shots.h

    define TIROS_H
    int c;
    itemDeJogo *tiros
    GLMmodel **tiro
    NUM_MAX_TIROS
    itemDeJogo *item
    Texture *texturaTiro, char *filePath
    itemDeJogo *tiros, Texture texturaTiro, GLMmodel *tiro
    caixaColisao - /* collision box with an array of 8 x,y,z points*/ - collision_box
    *colisaoTiroDefault
    itemDeJogo *tiros

### Sollar/src/logger.c
buf - buffer
t - time_in_seconds
stat - file_status /* to know if a file was created */
struct stat - struct status /* name of the struct that inform the status */
arquivo - filename
linha - line
log - log_file /* pointer to the log file */
p - char_pointer /* pointer to actual char in a text */
r - new_char /* the new char that will replace the actual char */

## Descrição das variáveis - PostWar

### Pacote source
### Arquivo main.cpp

    retorno_input – Recebe o resultado da função get_Input()

### Sub pacote features
### Sub pacote Input
### Arquivo input.cpp

    SDL_Event event - 
    Vetor_mouse *vetor_mouse – Informa a posição do mouse
    click - 
    number - 

### Sub pacote MiscTasks
### Arquivo audio.cpp

    Mix_Music *musica_selecao_de_estagio – ponteiro para seleção de música do estágio
    Mix_Music *musica_fase_1 – ponteiro para música da fase 1
    Mix_Music *musica_fase_2 - ponteiro para música da fase 2
    Mix_Music *musica_fase_3 - ponteiro para música da fase 3
    Mix_Music *musica_fase_4 - ponteiro para música da fase 4
    Mix_Music *musica_fase_5 - ponteiro para música da fase 5
    Mix_Chunk *efeito_morte – ponteiro para o efeito do mouse
    Mix_Chunk *efeito_tiro_soldado – ponteiro para o efeito do tiro do soldado
    Mix_Chunk *efeito_game_over – ponteiro de efeito para som de game over
    Mix_Chunk *efeito_level_up – ponteiro de efeito para level up
    Mix_Chunk *efeito_metralhadora – ponteiro de efeito para o som da metralhadora
    Mix_Chunk *efeito_selecao_ok – ponteiro de som de efeito da seleção do ok
    Mix_Chunk *efeito_sirene – ponteiro para o som de efeito de sirene
    Mix_Chunk *efeito_tanque_movendo – ponteiro para o som de efeito do tanque se movendo
    Uint16 audio_format – recebe um formato de audio
    musica_tela_de_abertura – música que toca na tela de abertura do jogo
    musica_fase_1 – música que toca na primeira fase
    musica_creditos – música tocada na exibição de créditos
    efeito_click – efeito do clique do mouse
    efeito_selecao_ok – som da seleção do botão ok
    efeito_selecao_cancelar – som da seleção do botão cancelar
    efeito_tiro_soldado – som do tiro da arma do soldado
    efeito_metralhadora – som da metralhadora do soldado
    efeito_morte – som da morte do soldado
    efeito_explosao – som de explosão
    Mix_Chunk *som - 
    Mix_Music *mus - 
    char *nome - 
    struct _Mix_Music *nome_da_musica – ponteiro para o nome da música
    struct Mix_Chunk *nome_do_efeito – ponteiro para o nome do efeito

### Arquivo fontes.cpp

    string texto – recebe texto
    SDL_Surface* screen – ponteiro para tela do texto
    int x – valor para o eixo x da tela
    int y - valor para o eixo y da tela
    int size – tamanho para fonte
    char fonte[] - array para fonte
    TTF_Font *font - ponteiro para fonte do texto
    const char *txt – ponteiro para o texto a ser recebido
    SDL_Color cor – recebe a cor do texto
    SDL_Surface *escrita – ponteiro para a renderização da escrita
    SDL_Rect pos – recebe a posição da escrita

### Arquivo misktasks.cpp

    int x_min – valor mínimo para o eixo x
    int x_max - valor máximo para o eixo x
    int x – valor para o eixo x
    int y_min - valor mínimo para o eixo y
    int y_max - valor máximo para o eixo y
    int y – valor para o eixo y

### Sub pacote Network
### Arquivo client.cpp

    TCPsocket Cserver – 
    char ip_text[] - recebe uma sequencia de ip
    IPaddress ip – endereço de ip

### Arquivo network.cpp

    TCPsocket maquina - 
    char text[] - texto da mensagem
    char *text – ponteiro para o texto da mensagem

### Arquivo server.cpp

    TCPsocket Sclient – endereço cliente
    TCPsocket server – endereço do servidor
    IPaddress ip – endereço de ip
    Sub pacote RenderWorld

### Arquivo draw.cpp

    SDL_Surface *surface – ponteiro para superfície do desenho
    int x - 
    int y - 
    int bpp - 
    Uint8 *p - 

### Arquivo load_image.cpp

    string path1 - 
    SDL_Surface *screen – ponteiro para tela
    SDL_Surface *pic – ponteiro para figura 
    SDL_Surface *pic2 – ponteiro pra figura 2
    SDL_Surface *image – ponteiro para imagem
    int x - 
    int y - 

### Arquivo renderworld.cpp

    SDL_Surface *screen – ponteiro para tela
    string tela – endereço da imagem da tela
    SDL_Surface *preta – ponteiro para imagem da tela preta
    string um - endereço da imagem da tela 1
    SDL_Surface *end1 – ponteiro para carregar imagem 1
    string dois - endereço da imagem da tela 2
    SDL_Surface *end2 - ponteiro para carregar imagem 2
    string tres - endereço da imagem da tela 3
    SDL_Surface *end3 - ponteiro para carregar imagem 3
    string quatro - endereço da imagem da tela 4
    SDL_Surface *end4 - ponteiro para carregar imagem 4
    string cinco - endereço da imagem da tela 5
    SDL_Surface *end5 - ponteiro para carregar imagem 5

### Arquivo video.cpp

    int red – valor de cores
    int green - valor de cores
    int blue - valor de cores
    int ar – inicialização do aúdio
    int rf - 
    int rc – inicialização do vídeo
    const string appName – nome da aplicação
    const string resourcesDirectory – endereço da renderização
    string icon – nome da imagem do ícone
    string iconPath – caminho do ícone
    SDL_Surface *screen – ponteiro para tela
    int width – valor da largura
    int height – valor da altura
    bitsPerPixel – quantidade de pixels por bit
    Uint32 videoOptions – opções de video

### Sub pacote UpdateObjects
### Arquivo ataque_unidade.cpp

    char efeito_ataque – descreve o efeito do ataque
    Mix_Chunk *efeito_tiro_tanque – ponteiro para o efeito do tiro do tanque
    Mix_Chunk *efeito_tiro_helicoptero – ponteiro para o efeito do tiro do helicóptero
    SDL_Surface *screen – ponteiro para tela
    int x – valor do eixo x
    int y – valor do eixo y
    int totalElapsedTime – total do tempo decorrido
    int delay – valor do delay 
    int lastdt - 
    string tipoquartel – define o tipo de quartel
    Unidade *temp - 
    Unidade *temp_defensor - 
    SDL_Surface *temp_s - 
    SDL_Surface *temp_s2 - 
    int n_sprites – quantidade de imagens
    int tamanho_sprites – tamanho das imagens
    int n_sprites2 – quantidade de imagens oponente
    int tamanho_sprites2 – tamanho das imagens do oponente
    int w – seleção da largura
    int s – seleção da  altura
    int w_def – definição da largura
    int s_def – definição da altura
    string cor – cor do jogador
    string cor2 – cor do oponente
    string tipo – define o tipo de ataque como metralhadora
    string tipo2 - define o tipo de ataque como soldado
    string tipo3 - define o tipo de ataque como helicóptero
    string tipo4 - define o tipo de ataque como tanque
    SDL_Rect cutBox – porção da caixa
    SDL_Rect cutBox2 – porção da caixa do oponente
    int tempo_delay – tempo de espera
    int dt - 
    SDL_Rect dest - 
    SDL_Rect dest2 - 

### Arquivo condicao_fim_do_jogo.cpp

    SDL_Surface *screen – ponteiro para tela
    Unidade *temp - 
    string tipo - 
    string mensagem – mensagem de derrota

### Arquivo dano_ataque.cpp

    Mix_Chunk *efeito_explosao - ponteiro para efeito de explosao
    int lastdt - 
    int totalElapsedTime - tempo total decorrido
    int delay - atrazo para a explosão
    string derrotado - 
    SDL_Surface *screen - ponteiro para a tela
    string tipoquartel - define o quartel a ser atacado
    string cor1 - define cor azul
    string cor2 - define cor vermelha
    int rand_defensor - valor randomico do defensor
    int rand_atacante - valor randomico do atacante
    Unidade *atacante - ponteiro para seleção do atacante
    Unidade *defensor - ponteiro para seleção do defensor
    int dano_no_atacante - define qual valor do dano no atacante
    int dano_no_defensor - define qual valor do dano no defensor
    string caminho - define o caminho para a figura da explosão
    SDL_Surface *explosao - ponteiro para carregamento da imagem da explosão
    int n_sprites - quantidade de entidades gráficas
    int tamanho_sprites - tamanho da entidade gráfica
    int tempo_delay - valor do tempo de atraso
    SDL_Rect cutBox - valores de cortes da caixa
    int dt - 
    SDL_Rect dest - 

### Arquivo mover_unidade.cpp

    SDL_Surface *screen - ponteiro para a tela
    int x -  valor do eixo x
    int y -  valor do eixo y
    int totalElapsedTime - tempo total decorrido
    int delay - 
    int lastdt - 
    string tipo1 - tipo de objeto quartel
    string tipo2 - tipo de objeto metralhadora
    Unidade *temp - 
    SDL_Rect cutBox - valores de cortes da caixa
    int tempo_delay - valor do tempo de atraso
    int w - seleção da largura
    int s - seleção da altura
    int dt - 
    SDL_Rect dest - 