# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T05:37:26.223282+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `75.92` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0019` n `13`; crypto_alt avg `-0.2804` n `239`; crypto_major avg `-0.1197` n `8`; equity avg `0.0042` n `168`; fx avg `-0.0014` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0095` n `20`; unknown avg `3.2372` n `1264`
- 1h: commodity avg `0.0039` n `13`; crypto_alt avg `-0.057` n `239`; crypto_major avg `0.1609` n `8`; equity avg `0.0515` n `168`; fx avg `-0.0008` n `6`; index avg `0.0096` n `27`; metal avg `0.0012` n `20`; unknown avg `4.4248` n `1260`
- 4h: commodity avg `-0.0054` n `13`; crypto_alt avg `-0.0925` n `239`; crypto_major avg `0.1325` n `8`; equity avg `0.3941` n `168`; fx avg `0.0037` n `6`; index avg `0.0463` n `27`; metal avg `0.0273` n `20`; unknown avg `0.4185` n `1244`
- 24h: commodity avg `0.0885` n `13`; crypto_alt avg `-2.0473` n `239`; crypto_major avg `-0.8488` n `8`; equity avg `0.4627` n `168`; fx avg `0.0027` n `6`; index avg `0.0448` n `27`; metal avg `0.0581` n `20`; unknown avg `0.6693` n `1053`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1504`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
