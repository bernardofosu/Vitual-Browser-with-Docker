ARG BASE_IMAGE=m1k1o/neko:base
FROM $BASE_IMAGE

ARG SRC_URL="https://download.mozilla.org/?product=firefox-latest&os=linux64&lang=en-US"

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends openbox xz-utils bzip2 ca-certificates wget file libgtk-3-0 libdbus-glib-1-2; \
    \
    # fetch latest release (actual file may be .xz or .bz2)
    wget -O /tmp/firefox.tar "$SRC_URL" --content-disposition; \
    mkdir -p /usr/lib; \
    # detect and extract with the right flag
    case "$(file -b --mime-type /tmp/firefox.tar)" in \
      application/x-xz)    tar -xJf /tmp/firefox.tar -C /usr/lib ;; \
      application/x-bzip2) tar -xjf /tmp/firefox.tar -C /usr/lib ;; \
      application/gzip)    tar -xzf /tmp/firefox.tar -C /usr/lib ;; \
      *) echo "Unknown Firefox archive type"; exit 1 ;; \
    esac; \
    # archive contains a top-level 'firefox/' directory
    ln -sf /usr/lib/firefox/firefox /usr/bin/firefox; \
    \
    # create a profile directory
    mkdir -p /home/neko/.mozilla/firefox/profile.default/extensions; \
    chown -R neko:neko /home/neko/.mozilla/firefox/profile.default; \
    \
    # clean up
    apt-get --purge autoremove -y xz-utils bzip2 file; \
    apt-get clean -y; \
    rm -rf /tmp/firefox.tar /var/lib/apt/lists/* /var/cache/apt/*
