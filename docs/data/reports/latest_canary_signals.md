# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T10:52:34.759299+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0735` n `13`; crypto_alt avg `-0.2059` n `240`; crypto_major avg `-0.03` n `8`; equity avg `-0.0718` n `168`; fx avg `-0.011` n `6`; index avg `-0.0101` n `27`; metal avg `0.0345` n `21`; unknown avg `-0.123` n `1267`
- 1h: commodity avg `0.0056` n `13`; crypto_alt avg `0.0063` n `240`; crypto_major avg `-0.0913` n `8`; equity avg `-0.0859` n `168`; fx avg `-0.0078` n `6`; index avg `-0.0016` n `27`; metal avg `0.1036` n `21`; unknown avg `2.5822` n `1257`
- 4h: commodity avg `0.2252` n `13`; crypto_alt avg `-0.1452` n `240`; crypto_major avg `-0.5307` n `8`; equity avg `-0.388` n `168`; fx avg `0.0686` n `6`; index avg `-0.0474` n `27`; metal avg `0.1199` n `21`; unknown avg `0.0498` n `1231`
- 24h: commodity avg `1.3011` n `13`; crypto_alt avg `-1.4165` n `240`; crypto_major avg `-2.0459` n `8`; equity avg `-1.0292` n `168`; fx avg `-0.0063` n `6`; index avg `-0.0538` n `27`; metal avg `-0.0907` n `21`; unknown avg `4.4835` n `1106`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0633`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0533`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0501`, n `668`, weak_sample_signal
