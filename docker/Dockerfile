# Imagen para ver el curso en local igual que lo publica GitHub Pages.
FROM ruby:3.3-slim
RUN apt-get update && apt-get install -y --no-install-recommends build-essential git
WORKDIR /gems
COPY Gemfile ./
RUN bundle install
ENV BUNDLE_GEMFILE=/gems/Gemfile
# El repositorio se monta en /site en solo lectura; Jekyll escribe .sass-cache
# en el directorio de trabajo, por eso arranca desde otro.
WORKDIR /work
EXPOSE 4000
CMD ["bundle", "exec", "jekyll", "serve", "--host", "0.0.0.0", "--source", "/site", "--destination", "/tmp/_site", "--force_polling"]
