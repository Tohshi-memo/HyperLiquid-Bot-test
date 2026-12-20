# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T20:25:04.061647+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0107` n `13`; crypto_alt avg `0.0469` n `240`; crypto_major avg `0.0483` n `8`; equity avg `0.0092` n `170`; fx avg `-0.0013` n `6`; index avg `0.0081` n `27`; metal avg `-0.0003` n `21`; unknown avg `0.5652` n `1289`
- 1h: commodity avg `-0.0363` n `13`; crypto_alt avg `0.1065` n `240`; crypto_major avg `0.1423` n `8`; equity avg `0.0668` n `170`; fx avg `0.0066` n `6`; index avg `0.0079` n `27`; metal avg `0.0074` n `21`; unknown avg `0.9034` n `1245`
- 4h: commodity avg `-0.0327` n `13`; crypto_alt avg `0.5615` n `240`; crypto_major avg `0.9918` n `8`; equity avg `0.2981` n `170`; fx avg `0.0077` n `6`; index avg `0.0228` n `27`; metal avg `0.0259` n `21`; unknown avg `0.6468` n `1215`
- 24h: commodity avg `0.0031` n `13`; crypto_alt avg `-0.0953` n `240`; crypto_major avg `0.4343` n `8`; equity avg `-0.1568` n `170`; fx avg `0.0084` n `6`; index avg `0.0021` n `27`; metal avg `0.0081` n `21`; unknown avg `0.134` n `1000`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.082`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0741`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0696`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0666`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0621`, n `669`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0574`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0562`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0557`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.053`, n `669`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0525`, n `669`, weak_sample_signal
