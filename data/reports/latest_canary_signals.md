# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T13:52:25.279272+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `78.0` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0056` n `13`; crypto_alt avg `-0.0348` n `240`; crypto_major avg `0.062` n `8`; equity avg `0.0275` n `169`; fx avg `-0.0021` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0069` n `21`; unknown avg `1.0284` n `1279`
- 1h: commodity avg `0.0112` n `13`; crypto_alt avg `0.1899` n `240`; crypto_major avg `0.2523` n `8`; equity avg `0.0607` n `169`; fx avg `-0.0135` n `6`; index avg `0.0029` n `27`; metal avg `-0.0064` n `21`; unknown avg `0.2856` n `1267`
- 4h: commodity avg `-0.0027` n `13`; crypto_alt avg `-0.1564` n `240`; crypto_major avg `-0.4435` n `8`; equity avg `-0.1799` n `169`; fx avg `0.0061` n `6`; index avg `-0.0167` n `27`; metal avg `0.0082` n `21`; unknown avg `133.0331` n `1220`
- 24h: commodity avg `0.0545` n `13`; crypto_alt avg `0.9905` n `240`; crypto_major avg `0.43` n `8`; equity avg `0.2435` n `169`; fx avg `0.0132` n `6`; index avg `0.0229` n `27`; metal avg `0.049` n `21`; unknown avg `3.8733` n `1105`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1487`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1363`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
