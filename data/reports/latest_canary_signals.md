# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T15:37:28.398828+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.1602` n `240`; crypto_major avg `0.0261` n `8`; equity avg `0.0689` n `170`; fx avg `-0.0212` n `6`; index avg `0.0193` n `27`; metal avg `-0.0307` n `21`; unknown avg `-0.0246` n `1277`
- 1h: commodity avg `0.0973` n `13`; crypto_alt avg `0.5218` n `240`; crypto_major avg `1.2425` n `8`; equity avg `-0.0472` n `170`; fx avg `-0.0366` n `6`; index avg `0.0372` n `27`; metal avg `0.0257` n `21`; unknown avg `0.2819` n `1257`
- 4h: commodity avg `0.3509` n `13`; crypto_alt avg `0.5377` n `240`; crypto_major avg `1.0609` n `8`; equity avg `0.8831` n `170`; fx avg `-0.0859` n `6`; index avg `0.0639` n `27`; metal avg `0.0054` n `21`; unknown avg `0.0625` n `1245`
- 24h: commodity avg `0.2248` n `13`; crypto_alt avg `0.14` n `240`; crypto_major avg `-0.4276` n `8`; equity avg `0.8482` n `170`; fx avg `0.0309` n `6`; index avg `0.1163` n `27`; metal avg `-0.2354` n `21`; unknown avg `280.266` n `1110`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1365`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1246`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
