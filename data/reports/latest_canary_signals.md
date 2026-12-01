# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T19:07:30.716344+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0477` n `13`; crypto_alt avg `-0.0182` n `240`; crypto_major avg `-0.0487` n `8`; equity avg `0.1353` n `168`; fx avg `0.0085` n `6`; index avg `0.0089` n `27`; metal avg `-0.016` n `21`; unknown avg `4.6448` n `1252`
- 1h: commodity avg `0.0145` n `13`; crypto_alt avg `0.484` n `240`; crypto_major avg `0.7127` n `8`; equity avg `0.3351` n `168`; fx avg `0.0298` n `6`; index avg `0.0183` n `27`; metal avg `0.0548` n `21`; unknown avg `6.0281` n `1242`
- 4h: commodity avg `-0.1228` n `13`; crypto_alt avg `0.4855` n `240`; crypto_major avg `0.1436` n `8`; equity avg `1.2126` n `168`; fx avg `0.0852` n `6`; index avg `0.0865` n `27`; metal avg `-0.0934` n `21`; unknown avg `4.8482` n `1208`
- 24h: commodity avg `1.203` n `13`; crypto_alt avg `3.628` n `240`; crypto_major avg `3.7833` n `8`; equity avg `3.1242` n `168`; fx avg `0.0952` n `6`; index avg `0.2264` n `27`; metal avg `0.036` n `21`; unknown avg `45.8774` n `1084`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0658`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0585`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0529`, n `668`, weak_sample_signal
