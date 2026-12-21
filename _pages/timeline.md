<style>
  .website-timeline {
    position: relative;
    border-left: 3px solid #00ff99;
    margin: 40px 0 40px 15px;
    padding-left: 30px;
  }

  .timeline-item {
    position: relative;
    margin-bottom: 35px;
    padding: 25px;
    border: 1px solid #444444;
    border-radius: 12px;
    transition: 0.25s ease;
  }

  .timeline-item::before {
    content: "";
    position: absolute;
    top: 30px;
    left: -40px;
    width: 15px;
    height: 15px;
    background: #00ff99;
    border-radius: 50%;
    box-shadow: 0 0 10px rgba(0,255,153,0.5);
  }

  .timeline-item:hover {
    border-color: #00ff99;
    box-shadow: 0 0 20px rgba(0,255,153,0.4);
    transform: translateY(-3px);
  }

  .timeline-step {
    color: #ffffff;
    font-size: 0.85em;
    font-weight: bold;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .timeline-item h2 {
    margin: 10px 0;
    padding: 0;
    border: none;
    font-size: 1.4em;
  }

  .timeline-item p {
    margin-bottom: 0;
    opacity: 0.85;
  }

  @media (max-width: 600px) {
    .website-timeline {
      padding-left: 20px;
      margin-left: 8px;
    }

    .timeline-item {
      padding: 18px;
    }

    .timeline-item::before {
      left: -30px;
    }
  }
</style>
