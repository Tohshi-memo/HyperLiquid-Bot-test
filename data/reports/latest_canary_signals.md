# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T04:52:23.857464+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0092` n `13`; crypto_alt avg `-0.0148` n `240`; crypto_major avg `-0.0438` n `8`; equity avg `0.0569` n `170`; fx avg `-0.0131` n `6`; index avg `0.0023` n `27`; metal avg `-0.002` n `21`; unknown avg `-0.1047` n `1278`
- 1h: commodity avg `-0.0219` n `13`; crypto_alt avg `0.2136` n `240`; crypto_major avg `-0.0601` n `8`; equity avg `0.2115` n `170`; fx avg `-0.0196` n `6`; index avg `0.0258` n `27`; metal avg `0.0296` n `21`; unknown avg `-0.3977` n `1240`
- 4h: commodity avg `0.3384` n `13`; crypto_alt avg `2.1201` n `240`; crypto_major avg `1.4409` n `8`; equity avg `0.901` n `170`; fx avg `-0.0407` n `6`; index avg `0.0395` n `27`; metal avg `0.2934` n `21`; unknown avg `1.3632` n `1232`
- 24h: commodity avg `1.0374` n `13`; crypto_alt avg `1.2316` n `240`; crypto_major avg `0.4536` n `8`; equity avg `3.1554` n `170`; fx avg `-0.141` n `6`; index avg `0.2324` n `27`; metal avg `0.1473` n `21`; unknown avg `1.5375` n `1085`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.175`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0453`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0413`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0321`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0306`, n `668`, weak_sample_signal
