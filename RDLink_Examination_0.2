// ==UserScript==
// @name        RDLink Examination 🔵
// @namespace        http://tampermonkey.net/
// @version        0.2
// @description        リダイレクト用・インストール用リンクカードからリポジトリを開く「Shift+左Click」
// @author        GitHub User & Ameba Blog User
// @match        https://ameblo.jp/*
// @icon        https://www.google.com/s2/favicons?sz=64&domain=ameba.jp
// @noframes
// @grant        none
// @updateURL        https://github.com/personwritep/RDLink_Examination/raw/main/RDLink_Examination.user.js
// @downloadURL        https://github.com/personwritep/RDLink_Examination/raw/main/RDLink_Examination.user.js
// ==/UserScript==



document.addEventListener('click', open_repo);

function open_repo(event){
    let targetElement=
        event.target instanceof Element ? event.target : event.target.parentElement;
    let link_card=targetElement?.closest('.ogpCard_link');
    if(link_card && event.shiftKey){
        event.preventDefault();
        let link_url=link_card.getAttribute('href');
        let parts= link_url.split('/');

        if(link_url.includes('/raw/main/')){ // インストールリンクの場合
            let to_url=parts.slice(0, 5).join('/');
            window.open(to_url, '_blank'); }

        else if(link_url.includes('github.io')){ // リダイレクトリンクの場合
            let owner=parts.slice(2, 4).join('/');
            owner=owner.replace('.github.io', '');
            let to_url='https://github.com/'+ owner;
            window.open(to_url, '_blank'); }

        else{
            alert("⛔「Github」のリンクではないので処理できません"); }

    }

} // open_repo()
