# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T11:37:35.160882+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.53` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0265` n `13`; crypto_alt avg `-0.1561` n `240`; crypto_major avg `-0.0851` n `8`; equity avg `-0.0249` n `206`; fx avg `-0.0073` n `6`; index avg `-0.0024` n `27`; metal avg `-0.0074` n `21`; unknown avg `-0.0685` n `1368`
- 1h: commodity avg `0.0668` n `13`; crypto_alt avg `0.2883` n `240`; crypto_major avg `0.3029` n `8`; equity avg `0.2826` n `206`; fx avg `-0.0248` n `6`; index avg `0.0247` n `27`; metal avg `0.0059` n `21`; unknown avg `2.0565` n `1288`
- 4h: commodity avg `0.1728` n `13`; crypto_alt avg `0.1708` n `240`; crypto_major avg `0.4409` n `8`; equity avg `0.3597` n `206`; fx avg `0.0164` n `6`; index avg `0.0251` n `27`; metal avg `0.0235` n `21`; unknown avg `6.4811` n `1148`
- 24h: commodity avg `-0.2549` n `13`; crypto_alt avg `-3.3168` n `240`; crypto_major avg `-2.5693` n `8`; equity avg `-1.9907` n `206`; fx avg `0.0959` n `6`; index avg `-0.1537` n `27`; metal avg `-0.4084` n `21`; unknown avg `4.5766` n `999`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1256`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
