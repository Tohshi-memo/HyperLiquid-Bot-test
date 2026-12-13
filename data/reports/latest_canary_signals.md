# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T19:07:27.528358+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.019` n `13`; crypto_alt avg `-0.0808` n `240`; crypto_major avg `-0.0789` n `8`; equity avg `-0.008` n `169`; fx avg `-0.0006` n `6`; index avg `0.0021` n `27`; metal avg `-0.0001` n `21`; unknown avg `0.0133` n `1259`
- 1h: commodity avg `-0.0216` n `13`; crypto_alt avg `0.0885` n `240`; crypto_major avg `0.0583` n `8`; equity avg `0.0027` n `169`; fx avg `0.0109` n `6`; index avg `0.0047` n `27`; metal avg `0.0056` n `21`; unknown avg `-0.4973` n `1261`
- 4h: commodity avg `-0.0622` n `13`; crypto_alt avg `-0.1703` n `240`; crypto_major avg `-0.0318` n `8`; equity avg `-0.0966` n `169`; fx avg `0.0038` n `6`; index avg `-0.0095` n `27`; metal avg `0.0062` n `21`; unknown avg `258.7482` n `1211`
- 24h: commodity avg `-0.028` n `13`; crypto_alt avg `0.4561` n `240`; crypto_major avg `1.1103` n `8`; equity avg `0.1726` n `169`; fx avg `0.0096` n `6`; index avg `0.0263` n `27`; metal avg `0.0299` n `21`; unknown avg `0.4135` n `1058`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1463`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1458`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1306`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
