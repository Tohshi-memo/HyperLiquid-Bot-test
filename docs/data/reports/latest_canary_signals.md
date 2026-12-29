# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T18:07:57.704782+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0079` n `13`; crypto_alt avg `-0.341` n `240`; crypto_major avg `-0.2481` n `8`; equity avg `-0.154` n `206`; fx avg `-0.0084` n `6`; index avg `-0.0091` n `27`; metal avg `-0.015` n `21`; unknown avg `2.6181` n `1382`
- 1h: commodity avg `-0.065` n `13`; crypto_alt avg `-0.5372` n `240`; crypto_major avg `-0.9281` n `8`; equity avg `-0.2333` n `206`; fx avg `-0.0233` n `6`; index avg `-0.0077` n `27`; metal avg `-0.0931` n `21`; unknown avg `18.5096` n `1382`
- 4h: commodity avg `-0.1895` n `13`; crypto_alt avg `-0.5127` n `240`; crypto_major avg `-0.8853` n `8`; equity avg `-0.9095` n `206`; fx avg `-0.1391` n `6`; index avg `-0.0666` n `27`; metal avg `-0.4067` n `21`; unknown avg `16.2841` n `1364`
- 24h: commodity avg `-0.1956` n `13`; crypto_alt avg `0.7256` n `240`; crypto_major avg `-1.3957` n `8`; equity avg `-0.0346` n `206`; fx avg `-0.1797` n `6`; index avg `-0.0066` n `27`; metal avg `-0.0895` n `21`; unknown avg `22.4029` n `1134`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1398`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1299`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
