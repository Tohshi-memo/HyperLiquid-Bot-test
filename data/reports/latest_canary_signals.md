# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T00:37:27.510782+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0002` n `13`; crypto_alt avg `0.3016` n `240`; crypto_major avg `0.6794` n `8`; equity avg `0.2008` n `170`; fx avg `0.0034` n `6`; index avg `0.0151` n `27`; metal avg `0.0489` n `21`; unknown avg `1.0223` n `1278`
- 1h: commodity avg `-0.0073` n `13`; crypto_alt avg `0.4116` n `240`; crypto_major avg `0.8501` n `8`; equity avg `-0.0534` n `170`; fx avg `-0.032` n `6`; index avg `-0.0224` n `27`; metal avg `0.02` n `21`; unknown avg `0.5339` n `1252`
- 4h: commodity avg `0.0149` n `13`; crypto_alt avg `0.7096` n `240`; crypto_major avg `0.8311` n `8`; equity avg `0.0462` n `170`; fx avg `-0.0357` n `6`; index avg `-0.0362` n `27`; metal avg `0.1609` n `21`; unknown avg `0.3307` n `1172`
- 24h: commodity avg `0.8898` n `13`; crypto_alt avg `0.3096` n `240`; crypto_major avg `-0.1548` n `8`; equity avg `4.3251` n `170`; fx avg `-0.1976` n `6`; index avg `0.4455` n `27`; metal avg `-0.0636` n `21`; unknown avg `2.7219` n `1105`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0588`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0536`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0516`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0454`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0411`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0393`, n `668`, weak_sample_signal
