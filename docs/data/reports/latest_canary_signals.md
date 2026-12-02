# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T23:52:39.976260+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.7988` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7089` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0212` n `13`; crypto_alt avg `0.0323` n `240`; crypto_major avg `0.0625` n `8`; equity avg `-0.0242` n `168`; fx avg `0.0044` n `6`; index avg `-0.0051` n `27`; metal avg `-0.0656` n `21`; unknown avg `2.3201` n `1265`
- 1h: commodity avg `-0.0466` n `13`; crypto_alt avg `-0.8158` n `240`; crypto_major avg `-0.7932` n `8`; equity avg `-0.5895` n `168`; fx avg `-0.0124` n `6`; index avg `-0.0695` n `27`; metal avg `-0.1839` n `21`; unknown avg `41.6345` n `1201`
- 4h: commodity avg `-0.0014` n `13`; crypto_alt avg `-1.011` n `240`; crypto_major avg `-1.9117` n `8`; equity avg `-1.2411` n `168`; fx avg `-0.0038` n `6`; index avg `-0.1129` n `27`; metal avg `-0.2028` n `21`; unknown avg `9.1898` n `1097`
- 24h: commodity avg `0.1644` n `13`; crypto_alt avg `-0.8554` n `240`; crypto_major avg `-1.8039` n `8`; equity avg `-0.3324` n `168`; fx avg `-0.0613` n `6`; index avg `-0.0858` n `27`; metal avg `0.6858` n `21`; unknown avg `230.5866` n `986`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0557`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0539`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0518`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0496`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.043`, n `668`, weak_sample_signal
