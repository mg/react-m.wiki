Shadow that fades in
````css
shadowBelowOn: {
    transform: translateY(0) translateZ(0);
    transition: transform linear 90ms;
    opacity: 1;
}

shadowBelowOff: {
    position: absolute;
    height: 5px;
    width: 100%;
    top: 59px;
    left: 0;
    box-shadow: 0 4px 5px 0 rgba(0,0,0,0.14),0 1px 10px 0 rgba(0,0,0,0.12),0 2px 4px -1px rgba(0,0,0,0.2);
    z-index: 200;

    transform: translateY(-10px) translateZ(0);
    transition: transform linear 240ms;

    opacity: 0;
}
````