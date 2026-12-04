# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T17:22:33.416798+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.6982` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.6879` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.6581` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0312` n `13`; crypto_alt avg `0.1055` n `240`; crypto_major avg `0.4084` n `8`; equity avg `0.161` n `169`; fx avg `-0.0096` n `6`; index avg `0.0093` n `27`; metal avg `0.0492` n `21`; unknown avg `-0.0128` n `1263`
- 1h: commodity avg `-0.0095` n `13`; crypto_alt avg `-0.2279` n `240`; crypto_major avg `-0.2846` n `8`; equity avg `0.3435` n `169`; fx avg `-0.0107` n `6`; index avg `0.0159` n `27`; metal avg `0.1246` n `21`; unknown avg `161.4928` n `1251`
- 4h: commodity avg `-0.0442` n `13`; crypto_alt avg `-1.8644` n `240`; crypto_major avg `-1.6862` n `8`; equity avg `-0.0281` n `169`; fx avg `0.0554` n `6`; index avg `0.0017` n `27`; metal avg `1.012` n `21`; unknown avg `171.0944` n `1235`
- 24h: commodity avg `-0.9617` n `13`; crypto_alt avg `-3.9755` n `240`; crypto_major avg `-4.3225` n `8`; equity avg `-3.1967` n `169`; fx avg `0.0147` n `6`; index avg `-0.3768` n `27`; metal avg `0.1591` n `21`; unknown avg `156.2637` n `1097`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
